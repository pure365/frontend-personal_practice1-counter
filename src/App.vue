<template>
  <div style="border: 1px solid red; padding: 5px">
    <h1>My First Counter</h1>
    <p>
      {{ count }}
    </p>
    <div style="border: 1px solid red; padding: 5px">
      <button @click="decrease">-</button>
      <button @click="increase">+</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0,
    };
  },
  methods: {
    increase() {
      this.count++;
    },
    decrease() {
      this.count--;
    },
  },
};
</script>

<style>
div {
  text-align: center;
  margin-top: 60px;
}
p {
  font-size: 80px;
  font-weight: bold;
  color: #2c3e50;
}
button {
  font-size: 24px;
  padding: 12px 15px;
  margin: 0 10px;
  border: none;
  width: 60px;
  height: 60px;
  border-radius: 8px;
  cursor: pointer;
  background-color: antiquewhite;
}
button:hover {
  background-color: rgb(248, 194, 112);
}
</style>
