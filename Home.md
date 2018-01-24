# 1.:is(动态组件)的用途</br>
简单的来说，就是将几个组件放在一个挂载点下，然后根据父组件的某个变量来决定显示哪个，或者不显示哪个。<br/>
动态切换：在挂载点使用compontent标签，然后使用v-bind:is="组件名",会自动去找匹配的组件名，如果没有，则不显示；改变挂载的组件，只需改变is指令的值即可。<br/>
`<template>
  <div id="app">
    <img src="./assets/logo.png">
    <HelloWorld/>
    <button @click="toshow">点击显示某一个子组件</button>
    <component v-bind:is="which_to_show"></component>
  </div>
</template>

<script>
import HelloWorld from './components/HelloWorld'
import IsOne from './components/isone'
import IsTwo from './components/istwo'

export default {
  name: 'App',
  data(){
    return{
      which_to_show:"first"
    }
  },
  components: {
    HelloWorld,
    first:IsOne,
    second:IsTwo
  },
  methods:{
    toshow(){
      var arr = ['first','second'];
      var index = arr.indexOf(this.which_to_show);
      console.log(index);
      if(index < 1){
        this.which_to_show = arr[index+1];
      }else{
        this.which_to_show = arr[0];
      }
    }
  }
}
</script>`


