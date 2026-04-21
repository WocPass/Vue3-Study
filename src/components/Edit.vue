<script setup>
// TODO: 编辑
import { ref } from "vue";
import axios from "axios";
// 弹框开关
const dialogVisible = ref(false);

const form = ref({
  id: "",
  name: "",
  place: "",
});

const open = (item) => {
  const { name, place, id } = item;
  dialogVisible.value = true;
  form.value.id = id;
  form.value.name = name;
  form.value.place = place;
};

const emit = defineEmits(["update-list"]);

const onSubmit = async () => {
  if (form.value.name && form.value.place) {
    await axios.patch(`/edit/${form.value.id}`, form.value);
    dialogVisible.value = false;
    emit("update-list");
  }
};

defineExpose({
  open,
});
</script>

<template>
  <el-dialog v-model="dialogVisible" title="编辑" width="400px">
    <el-form label-width="50px">
      <el-form-item label="姓名">
        <el-input placeholder="请输入姓名" v-model="form.name" />
      </el-form-item>
      <el-form-item label="籍贯">
        <el-input placeholder="请输入籍贯" v-model="form.place" />
      </el-form-item>
    </el-form>
    <template #footer>
      <span class="dialog-footer">
        <el-button @click="dialogVisible.value = false">取消</el-button>
        <el-button type="primary" @click="onSubmit">确认</el-button>
      </span>
    </template>
  </el-dialog>
</template>

<style scoped>
.el-input {
  width: 290px;
}
</style>
