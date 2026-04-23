<script setup>
import { ref, onMounted } from "vue";
import * as THREE from "three";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader";
import { VRMLoaderPlugin, VRMHumanBoneName } from "@pixiv/three-vrm";

//------------------------------------------------ Variables -------------------------------------------//
const container = ref(null);

let currentVrm = null;
const clock = new THREE.Clock();
let audio = null;

const audio_url =
  "https://ambitionhire-metadata-dev.s3.ap-south-1.amazonaws.com/avatar_bot/questions/a4Ub4cX8BcwCFcg=_aq1.mp3";
const visemes = [
  "t",
  "E",
  "t",
  "p",
  "i",
  "@",
  "p",
  "a",
  "t",
  "i",
  "E",
  "s",
  "E",
  "t",
  "f",
  "sil",
];
const viseme_times = [
  6, 87, 140, 190, 258, 318, 369, 424, 551, 589, 672, 742, 832, 914, 1027, 1167,
];
const viseme_durations = [
  81, 53, 50, 68, 60, 51, 55, 127, 38, 83, 70, 90, 82, 113, 140, 150,
];

const visemeMap = {
  a: "aa",
  i: "ih",
  u: "ou",
  E: "ee",
  o: "oh",
  p: "aa",
  t: "aa",
  s: "ee",
  f: "ff",
  "@": "aa",
  sil: null,
};

// Strength per viseme (IMPORTANT)
const strengthMap = {
  aa: 1.0,
  ih: 0.6,
  ou: 0.8,
  ee: 0.5,
  oh: 0.9,
  ff: 0.4,
};
//-------------------------------------------- Methods ------------------------------------------------------------//
function getCurrentViseme(timeMs) {
  for (let i = 0; i < viseme_times.length; i++) {
    const start = viseme_times[i];
    const end = start + viseme_durations[i];

    if (timeMs >= start && timeMs <= end) {
      return visemes[i];
    }
  }
  return "sil";
}

function getVisemeData(timeMs) {
  for (let i = 0; i < viseme_times.length; i++) {
    const start = viseme_times[i];
    const duration = viseme_durations[i];
    const end = start + duration;

    if (timeMs >= start && timeMs <= end) {
      const progress = (timeMs - start) / duration;

      return {
        current: visemes[i],
        next: visemes[i + 1] || "sil",
        progress,
      };
    }
  }

  return { current: "sil", next: "sil", progress: 0 };
}

const TIME_SCALE = 2.5; // 🔥 try 1.5 → 2.5
//--------------------------------------------------- Life cycle hooks --------------------------------------------//
//separate onMOunted for audio play
onMounted(() => {
  audio = new Audio(audio_url);

  const startAudio = () => {
    audio.play();
    // window.removeEventListener("click", startAudio);
  };

  window.addEventListener("click", startAudio);
});

onMounted(() => {
  const scene = new THREE.Scene();

  const camera = new THREE.PerspectiveCamera(
    35,
    window.innerWidth / window.innerHeight,
    0.1,
    1000,
  );

  camera.position.set(0, 1.4, 2);

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);

  container.value.appendChild(renderer.domElement);

  scene.add(new THREE.DirectionalLight(0xffffff, 1));
  scene.add(new THREE.AmbientLight(0xffffff, 0.5));

  const loader = new GLTFLoader();
  loader.register((parser) => new VRMLoaderPlugin(parser));

  loader.load("/models/Zoey.vrm", (gltf) => {
    currentVrm = gltf.userData.vrm;

    currentVrm.scene.rotation.y = 2 * Math.PI;

    scene.add(currentVrm.scene);
  });

  function animate() {
    requestAnimationFrame(animate);

    const t = clock.getElapsedTime();
    const delta = clock.getDelta();
    const strength = 0.7; // tweak
    if (currentVrm) {
      // -------- Lip Sync (FIXED VERSION) --------
      if (audio && !audio.paused) {
        const OFFSET = 20; // reduce delay
        const timeMs = (audio.currentTime * 1000) / TIME_SCALE;

        let activeIndex = -1;

        for (let i = 0; i < viseme_times.length; i++) {
          const start = viseme_times[i];
          const end = start + viseme_durations[i];

          if (timeMs >= start && timeMs <= end) {
            activeIndex = i;
            break;
          }
        }

        // Reset all
        const keys = ["aa", "ih", "ou", "ee", "oh", "ff"];
        keys.forEach((k) => currentVrm.expressionManager.setValue(k, 0));

        if (activeIndex !== -1) {
          const viseme = visemes[activeIndex];
          const expression = visemeMap[viseme];

          if (expression) {
            const start = viseme_times[activeIndex];
            const duration = viseme_durations[activeIndex];

            const localTime = timeMs - start;

            // 👇 THIS IS THE KEY FIX
            let value = 1;

            // small easing at start & end only
            const edge = 30; // ms

            if (localTime < edge) {
              value = localTime / edge;
            } else if (localTime > duration - edge) {
              value = (duration - localTime) / edge;
            }

            value *= strengthMap[expression] || 0.8;

            currentVrm.expressionManager.setValue(expression, value);

            // -------- Jaw --------
            const jaw = currentVrm.humanoid.getNormalizedBoneNode("jaw");
            if (jaw) {
              jaw.rotation.x = -0.25 * value;
            }
          }
        }
      }
      // if (audio && !audio.paused) {
      //   const timeMs = audio.currentTime * 1000;

      //   const viseme = getCurrentViseme(timeMs);
      //   const expression = visemeMap[viseme];

      //   // Reset all first
      //   currentVrm.expressionManager.setValue("aa", 0);
      //   currentVrm.expressionManager.setValue("ih", 0);
      //   currentVrm.expressionManager.setValue("ou", 0);
      //   currentVrm.expressionManager.setValue("ee", 0);
      //   currentVrm.expressionManager.setValue("oh", 0);

      //   if (expression) {
      //     currentVrm.expressionManager.setValue(expression, strength);
      //   }
      // }

      // -------- Blinking animation --------
      const blink = Math.pow(Math.sin(t * 1.5), 20);
      currentVrm.expressionManager.setValue("blink", blink);

      // ------------- Arms -------------------------
      const rightArm = currentVrm.humanoid.getNormalizedBoneNode(
        VRMHumanBoneName.RightUpperArm,
      );

      const leftArm = currentVrm.humanoid.getNormalizedBoneNode(
        VRMHumanBoneName.LeftUpperArm,
      );

      rightArm.rotation.z = 1.3;

      leftArm.rotation.z = -1.3;

      currentVrm.update(delta);
    }

    renderer.render(scene, camera);
  }

  animate();
});
</script>

<template>
  <!------------------------- VRM Model ----------------->
  <div ref="container" class="h-[100vh] w-full"></div>
</template>
<style></style>
