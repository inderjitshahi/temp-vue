<script setup>
import { ref, onMounted } from "vue";
import * as THREE from "three";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader";
import { VRMLoaderPlugin, VRMHumanBoneName } from "@pixiv/three-vrm";

const container = ref(null);

let currentVrm = null;
const clock = new THREE.Clock();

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

    if (currentVrm) {
      // -------- Speaking animation --------
      const mouth = Math.abs(Math.sin(t * 6));
      currentVrm.expressionManager.setValue("aa", mouth);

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
