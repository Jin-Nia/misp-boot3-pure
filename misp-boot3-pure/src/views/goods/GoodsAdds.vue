<template>
  <div class="goods-add-container">
    <el-page-header content="商品录入" />
    <el-card>
      <el-form
        ref="goodsFormRef"
        :model="goodsForm"
        :rules="goodsRules"
        label-width="100px"
        class="goods-form"
      >
        <!-- 商品名称 -->
        <el-form-item label="商品名称" prop="name">
          <el-input
            v-model="goodsForm.name"
            placeholder="请输入商品名称"
            maxlength="50"
            show-word-limit
          />
        </el-form-item>

        <!-- 商品分类（下拉选择） -->
        <el-form-item label="商品分类" prop="cateId">
          <el-select
            v-model="goodsForm.cateId"
            placeholder="请选择商品分类"
            clearable
          >
            <el-option
              v-for="cate in cateList"
              :key="cate.id"
              :label="cate.name"
              :value="cate.id"
            />
          </el-select>
        </el-form-item>

        <!-- 商品价格 -->
        <el-form-item label="商品价格" prop="price">
          <el-input
            v-model="goodsForm.price"
            placeholder="请输入商品价格"
            type="number"
            precision="2"
            min="0"
            suffix="元"
          />
        </el-form-item>

        <!-- 商品库存 -->
        <el-form-item label="商品库存" prop="stock">
          <el-input
            v-model="goodsForm.stock"
            placeholder="请输入商品库存"
            type="number"
            min="0"
            integer
          />
        </el-form-item>

        <!-- 商品描述 -->
        <el-form-item label="商品描述" prop="desc">
          <el-input
            v-model="goodsForm.desc"
            placeholder="请输入商品描述"
            type="textarea"
            rows="4"
          />
        </el-form-item>

        <!-- 提交按钮 -->
        <el-form-item>
          <el-button type="primary" @click="submitForm">提交</el-button>
          <el-button @click="resetForm">重置</el-button>
        </el-form-item>
      </el-form>
    </el-card>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import { addGoods, getGoodsCate } from "@/api/goods";

// 表单引用
const goodsFormRef = ref(null);

// 表单数据
const goodsForm = ref({
  name: "", // 商品名
  cateId: "", // 分类ID
  price: "", // 价格
  stock: "", // 库存
  desc: "" // 描述
});

// 分类列表（下拉选项）
const cateList = ref([]);

// 表单校验规则
const goodsRules = ref({
  name: [{ required: true, message: "请输入商品名称", trigger: "blur" }],
  cateId: [{ required: true, message: "请选择商品分类", trigger: "change" }],
  price: [
    { required: true, message: "请输入商品价格", trigger: "blur" },
    { type: "number", message: "价格必须为数字", trigger: "blur" }
  ],
  stock: [
    { required: true, message: "请输入商品库存", trigger: "blur" },
    { type: "integer", message: "库存必须为整数", trigger: "blur" },
    { min: 0, message: "库存不能为负数", trigger: "blur" }
  ]
});

// 初始化：获取商品分类
onMounted(async () => {
  try {
    const res = await getGoodsCate();
    cateList.value = res.data || [];
  } catch (err) {
    console.error("获取分类失败：", err);
  }
});

// 提交表单
const submitForm = async () => {
  // 先校验表单
  const valid = await goodsFormRef.value.validate();
  if (!valid) return;

  try {
    // 调用录入接口
    await addGoods(goodsForm.value);
    ElMessage.success("商品录入成功！");
    // 重置表单
    resetForm();
  } catch (err) {
    ElMessage.error("商品录入失败：" + (err.message || "请重试"));
  }
};

// 重置表单
const resetForm = () => {
  goodsFormRef.value.resetFields();
  goodsForm.value = {
    name: "",
    cateId: "",
    price: "",
    stock: "",
    desc: ""
  };
};
</script>

<style scoped>
.goods-add-container {
  padding: 20px;
}
.goods-form {
  margin-top: 20px;
}
</style>