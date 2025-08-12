<script setup>
import { VueFlow, ConnectionMode } from "@vue-flow/core";
import "@vue-flow/core/dist/style.css";
import "@vue-flow/core/dist/theme-default.css";
import { ref } from "vue";

const nodes = ref([
  {
    id: "1",
    type: "default",
    label: "Node 1",
    position: { x: 100, y: 100 },
    sourcePosition: "right",
    targetPosition: "left",
  },
  {
    id: "2",
    type: "default",
    label: "Node 2",
    position: { x: 300, y: 100 },
    sourcePosition: "right",
    targetPosition: "left",
  },
]);

const edges = ref([]);

const onConnect = (params) => {
  edges.value.push(params);
};

const validateConnection = (connection, elements) => {
  console.log("s ", elements.sourceNode.id, "t ", elements.targetNode.id);

  return true; // Allow all connections for now
};
</script>

<template>
  <div style="height: 100vh; width: 100vw">
    <VueFlow
      v-model="nodes"
      v-model:edges="edges"
      @connect="onConnect"
      :connection-mode="ConnectionMode.Strict"
      :is-valid-connection="validateConnection"
    />
  </div>
</template>

<style>
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}

#app {
  height: 100vh;
  width: 100vw;
}
</style>
