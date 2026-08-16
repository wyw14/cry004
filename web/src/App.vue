<script setup lang="ts">const modules = ["多租户身份", "角色继承", "deny 优先", "令牌撤销和策略审计"]</script>
<template><main><h1>企业统一认证与 RBAC 权限中心</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>
