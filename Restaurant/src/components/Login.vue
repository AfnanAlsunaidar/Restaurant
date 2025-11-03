<template>


 <div class="container">

     <div>
        <div class="sign">
    <img class="logo" src="@/assets/logo.webp" alt="">
    <h2>Login</h2>
</div>
    

    <div class="register">
      
        <input type="text" placeholder="Enter Email" v-model="email"/>
        <input type="password" placeholder="Enter Password" v-model="password"/>
        <button @click="login">Login</button>

        <p><router-link to="/sign-up">Sign up</router-link></p>
    </div>
     </div>
    </div>

</template>

<script setup>
import {ref,onMounted} from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'

const router=useRouter()
const email=ref('')
const password=ref('')


const login=async()=>{

    let resault=await axios.get(
        `http://localhost:3000/users?email=${email.value}&password=${password.value}`
    )

    // console.log(resault, resault.data);
    

    if((resault.status === 201 || resault.status === 200)&&resault.data.length>0){
           
         localStorage.setItem('userInfo', JSON.stringify(resault.data));
            router.push('/');
    }
    else{
        alert('The email or the password not found');
        
    }
    
}

onMounted(()=>{
    let user=localStorage.getItem('userInfo')

    if(user){
        router.push('/')
    }

    else{
        router.push('/login')
    }
})


</script>

