<template>
  <div class="w-screen h-screen flex flex-col items-center justify-center bg-white text-center px-6">
    <main class="max-w-3xl">
      <h2 class="text-2xl font-semibold mb-4 text-gray-800">
        ยินดีต้อนรับเข้าสู่ระบบประเมินบุคลากร
      </h2>
      <p class="text-gray-600 text-lg leading-relaxed">
        ระบบนี้ถูกออกแบบมาเพื่อให้ผู้บริหารและบุคลากรสามารถประเมินผลการปฏิบัติงานได้อย่างสะดวก 
        สามารถกรอกแบบประเมิน ดูรายงาน และสรุปผลคะแนนได้ในที่เดียว
      </p>
    </main>
  </div>
</template>

<script>
export default {
  name: "Main",
};
</script>

<style scoped>
/* ปรับให้เต็มจอและไม่มี scroll bar */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow: hidden;
}
</style>