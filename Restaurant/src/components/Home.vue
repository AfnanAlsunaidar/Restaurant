<template>
    <Header />
    <h1>Hello User, welcome on Home Page</h1>

    
</template>


<script setup>

import { onMounted } from 'vue';
import { useRouter } from 'vue-router';

import Header from './Header.vue';

const router =useRouter()

onMounted(()=>{
    let user=localStorage.getItem('userInfo')

    if(!user){
        router.push('/sign-up')
    }

    
})

</script>