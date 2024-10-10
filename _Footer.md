## 个人工作任务——界面美化

## 1.商品详情界面增加一键回到顶部功能

1. **创建按钮**：首先，在你的 Vue 组件中创建一个按钮，用于触发回到顶部的动作。
2. **实现滚动逻辑**：使用 JavaScript 的 `window.scrollTo()` 方法来平滑滚动回顶部。
3. **使用 CSS**：可以使用 CSS 来增加按钮的样式和动画效果。

### Vue 组件

```
vue复制代码<template>
  <div>
    <button @click="scrollToTop" class="scroll-top-btn">回到顶部</button>
    <div class="content">
      <!-- 这里放你的内容，足够多以便需要滚动 -->
      <p v-for="n in 100" :key="n">这是内容 {{ n }}</p>
    </div>
  </div>
</template>

<script>
export default {
  methods: {
    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth', // 平滑滚动
      });
    },
  },
};
</script>

<style>
.scroll-top-btn {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 10px 20px;
  cursor: pointer;
  display: none; /* 初始隐藏 */
}

.scroll-top-btn.show {
  display: block; /* 显示按钮 */
}

.content {
  height: 2000px; /* 使内容足够长以便需要滚动 */
}
</style>
```

### 显示和隐藏按钮

可以根据页面滚动的位置来控制按钮的显示和隐藏。修改 `scrollToTop` 方法，加入一个监听滚动事件的逻辑：

```
javascript复制代码export default {
  data() {
    return {
      isVisible: false, // 控制按钮的显示状态
    };
  },
  mounted() {
    window.addEventListener('scroll', this.handleScroll);
  },
  beforeDestroy() {
    window.removeEventListener('scroll', this.handleScroll);
  },
  methods: {
    handleScroll() {
      this.isVisible = window.scrollY > 200; // 当滚动超过200px时显示按钮
    },
    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth',
      });
    },
  },
};
```

### 更新模板和样式

更新模板以便使用 `isVisible` 状态：

```
vue


复制代码
<button v-if="isVisible" @click="scrollToTop" class="scroll-top-btn">回到顶部</button>
```

### 完整代码

以下是整合后的完整代码：

```
vue复制代码<template>
  <div>
    <button v-if="isVisible" @click="scrollToTop" class="scroll-top-btn">回到顶部</button>
    <div class="content">
      <p v-for="n in 100" :key="n">这是内容 {{ n }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isVisible: false, // 控制按钮的显示状态
    };
  },
  mounted() {
    window.addEventListener('scroll', this.handleScroll);
  },
  beforeDestroy() {
    window.removeEventListener('scroll', this.handleScroll);
  },
  methods: {
    handleScroll() {
      this.isVisible = window.scrollY > 200; // 当滚动超过200px时显示按钮
    },
    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth',
      });
    },
  },
};
</script>

<style>
.scroll-top-btn {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 5px;
  padding: 10px 20px;
  cursor: pointer;
  display: none; /* 初始隐藏 */
}

.scroll-top-btn.show {
  display: block; /* 显示按钮 */
}

.content {
  height: 2000px; /* 使内容足够长以便需要滚动 */
}
</style>
```

# 2.优化History界面

1. **表格外观**：
   - 添加边框、阴影和圆角，使表格更具层次感。
   - 更改表头的背景色和字体样式，使其更具吸引力。
2. **按钮样式**：
   - 增加按钮的悬停效果和更好的配色，使其更具可点击性。
3. **对话框样式**：
   - 优化对话框的内容布局，增加内边距和字体样式，提高可读性。
4. **其他细节**：
   - 货币显示格式化，确保金额显示一致（如：￥200.00）。

### 优化后的代码

```
vue复制代码<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div class="transaction-history">
    <el-table :data="transactionData" stripe class="transaction-table">
      <el-table-column prop="transactionId" label="交易 ID" width="150" />
      <el-table-column prop="productName" label="商品名称" width="200" />
      <el-table-column prop="date" label="交易日期" width="180" />
      <el-table-column prop="quantity" label="数量" width="100" />
      <el-table-column prop="totalAmount" label="总金额" width="150" />
      <el-table-column label="操作" width="120">
        <template #default="scope">
          <el-button type="primary" size="small" @click="viewDetails(scope.row)" class="view-button">查看详情</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 交易详情对话框 -->
    <el-dialog v-model="dialogVisible" title="交易详情" width="50%">
      <div v-if="selectedTransaction" class="transaction-details">
        <p><strong>交易 ID:</strong> {{ selectedTransaction.transactionId }}</p>
        <p><strong>商品名称:</strong> {{ selectedTransaction.productName }}</p>
        <p><strong>交易日期:</strong> {{ selectedTransaction.date }}</p>
        <p><strong>数量:</strong> {{ selectedTransaction.quantity }}</p>
        <p><strong>总金额:</strong> ¥{{ selectedTransaction.totalAmount.toFixed(2) }}</p>
        <p><strong>备注:</strong> {{ selectedTransaction.notes || '无' }}</p>
      </div>

      <template v-slot:footer>
        <el-button @click="dialogVisible = false">关闭</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script>
export default {
  data() {
    return {
      transactionData: [
        {
          transactionId: 'T12345',
          productName: '商品A',
          date: '2024-09-10',
          quantity: 2,
          totalAmount: 200,
          notes: '快速发货'
        },
        {
          transactionId: 'T12346',
          productName: '商品B',
          date: '2024-09-11',
          quantity: 1,
          totalAmount: 150,
          notes: '包装完好'
        },
        {
          transactionId: 'T12347',
          productName: '商品C',
          date: '2024-09-12',
          quantity: 3,
          totalAmount: 450,
          notes: ''
        }
      ],
      dialogVisible: false,
      selectedTransaction: null
    };
  },
  methods: {
    viewDetails(transaction) {
      this.selectedTransaction = transaction;
      this.dialogVisible = true;
    }
  }
};
</script>

<style scoped>
.transaction-history {
  padding: 20px;
  background-color: #f7f9fc; /* 背景色 */
  border-radius: 8px; /* 圆角 */
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1); /* 阴影 */
}

.transaction-table {
  border-radius: 8px; /* 表格圆角 */
  overflow: hidden; /* 隐藏溢出部分 */
}

/* 表头样式 */
.el-table__header {
  background-color: #f5f7fa; /* 表头背景色 */
  color: #333; /* 字体颜色 */
  font-weight: bold; /* 加粗 */
}

/* 按钮样式 */
.view-button {
  transition: background-color 0.3s, color 0.3s;
}

.view-button:hover {
  background-color: #409eff; /* 悬停背景色 */
  color: white; /* 悬停字体颜色 */
}

/* 交易详情对话框样式 */
.transaction-details {
  padding: 20px; /* 内边距 */
  font-size: 14px; /* 字体大小 */
}
</style>
```

