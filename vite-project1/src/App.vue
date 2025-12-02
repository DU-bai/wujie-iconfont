<template>
  <div style="background-color: antiquewhite">
    <div>222222</div>
    <WujieVue
      style="height: 200px"
      name="project2"
      url="http://localhost:5175/"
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
