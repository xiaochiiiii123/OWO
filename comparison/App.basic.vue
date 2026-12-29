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
import {ref} from 'vue';
import Card from '../comparison/Card.basic.vue';
const courses=ref([{id:'c1',title:'Vue 入門',desc:'建立互動頁面'},{id:'c2',title:'AI 提示設計',desc:'說明需求'},{id:'c3',title:'元件化實作',desc:'重用畫面'}]);
</script>
<template><main><label>第一筆標題 <input v-model="courses[0].title"></label><Card v-for="course in courses" :key="course.id" :title="course.title" :desc="course.desc" /></main></template>
<style scoped>main{max-width:800px;margin:32px auto;font-family:'Microsoft JhengHei',sans-serif;}</style>
