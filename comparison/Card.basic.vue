<!--
 * description : 陳世銘的教育AI
 * keywords    : W8 Vue 元件化完整專案
 * author      : 陳世銘
 * favicon     : 【待填：favicon 網址】
 * ---
 * © 2026 Dr.SaMi 陳世銘（samichen@gmail.com）
 * https://sami.nibar.net
 
-->
<script setup>
defineProps({title:{type:String,default:'未命名'},desc:{type:String,default:'尚無說明'}});
</script>
<template><article class="card"><h3>{{ title }}</h3><p>{{ desc }}</p></article></template>
<style scoped>.card {padding:20px;border:1px solid #ccc;border-radius:12px;}</style>
