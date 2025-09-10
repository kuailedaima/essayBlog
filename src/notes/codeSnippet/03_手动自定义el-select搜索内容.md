---
title: 03-自定义el-select的搜索内容
category:
  - 前端
tag:
  - js
  - element-ui
---

<!-- more -->

### 背景功能
在某些业务里面需要从接口拿到值加载到<code>el-select</code>的输入域里面进行搜索，和正常打字搜索效果保持一样

```vue
<template>
  <div>
    <el-select
      ref="select"
      v-model="value"
      filterable
      clearable
      placeholder="请选择"
      style="width: 200px"
    >
      <el-option
        v-for="item in options"
        :key="item.value"
        :label="item.label"
        :value="item.value"
      />
    </el-select>

    <el-button @click="setInput">自定义搜索内容</el-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      value: '',
      options: [
        { value: '1', label: '苹果' },
        { value: '2', label: '香蕉' },
        { value: '3', label: '西瓜' }
      ]
    }
  },
  methods: {
    setInput() {
      // 获取 el-select 内部的 el-input 实例
      const inputRef = this.$refs.select.$el.querySelector('input');
      console.log('inputRef', inputRef);
      if (inputRef) {
        inputRef.value = "苹";
        // 关键：派发 input 事件，模拟用户输入
        inputRef.dispatchEvent(new Event('input'));
        inputRef.focus();
      }
    }
  }
}
</script>
```