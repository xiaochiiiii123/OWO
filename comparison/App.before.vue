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
import {ref,computed} from 'vue';
function state(){
 const courses=ref([{id:'c1',title:'Vue 入門',desc:'建立反應式互動頁面',price:1200,tags:['前端','入門'],available:true},{id:'c2',title:'AI 提示設計',desc:'用需求與驗收改善生成結果',price:900,tags:['AI','入門'],available:true},{id:'c3',title:'元件化實作',desc:'用 props 組裝課程卡片',price:1500,tags:['前端','實作'],available:false}]),query=ref(''),favorites=ref([]),compact=ref(false);
 let nextId=4;
 const filtered=computed(()=>courses.value.filter(c=>(c.title+' '+c.desc+' '+c.tags.join(' ')).includes(query.value.trim())));
 const count=computed(()=>courses.value.filter(c=>favorites.value.includes(c.id)).length);
 function toggle(id){const c=courses.value.find(c=>c.id===id);if(!c||!c.available)return;
   favorites.value=favorites.value.includes(id)?favorites.value.filter(x=>x!==id):[...favorites.value,id];}
 function add(){courses.value.push({id:'c'+nextId++,title:'新課程',desc:'這張由資料新增',price:600,tags:['新上架'],available:true});}
 function reverse(){courses.value.reverse();}
 function clear(){courses.value=[];favorites.value=[];}
 function reset(){courses.value=[{id:'c1',title:'Vue 入門',desc:'建立反應式互動頁面',price:1200,tags:['前端','入門'],available:true},{id:'c2',title:'AI 提示設計',desc:'用需求與驗收改善生成結果',price:900,tags:['AI','入門'],available:true},{id:'c3',title:'元件化實作',desc:'用 props 組裝課程卡片',price:1500,tags:['前端','實作'],available:false}];query.value='';favorites.value=[];nextId=4;}
 return {courses,query,favorites,compact,filtered,count,toggle,add,reverse,clear,reset};
}
const {courses,query,favorites,compact,filtered,count,toggle,add,reverse,clear,reset}=state();
</script>
<template><main><h1>W8 元件拆分前：相同功能</h1><div><label>搜尋課程 <input id="query" v-model="query" placeholder="輸入課程標題、說明或標籤"></label><label v-if="courses.length">編輯目前第一筆標題 <input id="firstTitle" v-model="courses[0].title"></label><div><button @click="add">新增假資料</button><button @click="reverse">反轉順序</button><button @click="clear">清空資料</button><button @click="reset">還原三筆</button></div><label><input id="compact" type="checkbox" v-model="compact" style="width:auto">縮小卡片間距</label><p class="result">總資料 <span id="allCount">{{ courses.length }}</span> 筆，符合搜尋 {{ filtered.length }} 筆，已收藏 <span id="savedCount">{{ count }}</span> 筆。</p><div class="cards" :class="{compact}"><article class="card" v-for="course in filtered" :key="course.id" :class="{selected:favorites.includes(course.id)}" :data-id="course.id"><h3>{{ course.title }}</h3><p>{{ course.desc }}</p><p>NT${{ course.price }}</p><p><span class="tag" v-for="tag in course.tags" :key="tag">{{ tag }}</span></p><p>{{ course.available ? '尚有名額' : '已額滿' }}</p><button type="button" :disabled="!course.available" @click="toggle(course.id)">{{ course.available ? (favorites.includes(course.id) ? '取消收藏' : '收藏課程') : '已額滿' }}</button></article></div><p v-if="!filtered.length" id="empty">目前沒有符合條件的課程。</p><p class="sub">課程與價格全部是假資料，不會送出真實選課或付款。重新整理會還原資料。</p></div><div style="text-align:center; font-size:11px; color:#555; padding:16px 0;">
  © 2026 Dr.SaMi <a href="https://sami.nibar.net" target="SaMi" style="color:#555;">陳世銘</a>（samichen@gmail.com）
</div></main></template>
<style scoped>
*{box-sizing:border-box}body{margin:0;background:#f5f4fb;color:#15173d;font:18px/1.7 "Microsoft JhengHei",sans-serif}main{font:18px/1.7 "Microsoft JhengHei",sans-serif;color:#15173d;max-width:1100px;margin:32px auto;padding:28px;background:white;border-radius:16px}h1{line-height:1.3}h2{font-size:25px}label{display:block;margin:12px 0}input,select,button{font:inherit;padding:9px 13px;max-width:100%;border:1px solid #ccc;border-radius:8px}button{margin:5px;background:#5b5fef;color:white;cursor:pointer}button:disabled{opacity:.5;cursor:default}.grid,.compare{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:20px}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px}.card{padding:20px;border:1px solid #d4d1ec;border-radius:12px;background:#faf9ff}.card h3{margin:0}.compact .card{padding:9px}.result{padding:15px;background:#f0eeff;color:#3b3db4}.tag{display:inline-block;background:#e5e2ff;padding:2px 8px;margin:3px;border-radius:5px}.selected{border:2px solid #5b5fef}.sub{color:#676982;font-size:15px}pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#f1eff9;padding:16px}a{color:#4547ba}[v-cloak]{display:none}@media(max-width:700px){main{margin:10px;padding:20px}.compare,.grid{grid-template-columns:1fr}input{width:100%}}
</style>
