<template>
  <div style="background-color: aliceblue">
    <div>111111</div>
    <WujieVue
      style="width: 100%; height: 300px"
      name="project1"
      url="http://localhost:5174/"
      :plugins="plugins"
    ></WujieVue>
  </div>
</template>

<script setup lang="ts">
const plugins = [
  {
    patchElementHook(element: any, iframeWindow: any) {
      if (element.nodeName === 'STYLE') {
        element.insertAdjacentElement = function (_position: any, ele: any) {
          iframeWindow.document.head.appendChild(ele)
        }
      }
    }
  },
  {
    cssBeforeLoaders: [
      {
        content:
          'html{height:100%}body{position: relative!important;height:100%;margin:0;}'
      }
    ]
  }
]
</script>

<style scoped></style>
