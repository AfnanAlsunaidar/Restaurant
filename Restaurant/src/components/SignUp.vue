<template>

    <div class="container">

     <div>
        <div class="sign">
    <img class="logo" src="@/assets/logo.webp" alt="">
    <h2>Sign Up</h2>
</div>
    

    <div class="register">
        <input type="text" placeholder="Enter Name" v-model="name"/>
        <input type="text" placeholder="Enter Email" v-model="email"/>
        <input type="password" placeholder="Enter Password" v-model="password"/>
        <button @click="signUp">Sign up</button>
        <p><router-link to="/login">Login</router-link></p>
    </div>
     </div>
    </div>
    
</template>

<script setup>
import axios from 'axios'
import {onMounted, ref} from 'vue'

import { useRouter } from 'vue-router'

const router=useRouter()

const name=ref('')
const email=ref('')
const password=ref('')


const signUp = async () => {
    try {
        // Basic validation
        if (!name.value || !email.value || !password.value) {
            alert("Please fill in all fields");
            return;
        }
        
        if (!email.value.includes('@')) {
            alert("Please enter a valid email");
            return;
        }

        let result = await axios.post("http://localhost:3000/users", {
            name: name.value,
            password: password.value,
            email: email.value
        });

        if(result.status === 201 || result.status === 200) {
            
            localStorage.setItem('userInfo', JSON.stringify(result.data));
            router.push('/');
        }
    } catch (error) {
        console.error("Sign up failed:", error);
        alert("Sign up failed. Please try again.");
    }
}

onMounted(()=>{
    let user=localStorage.getItem('userInfo')

    if(user){
        router.push('/')
    }

    else{
        router.push('/sign-up')
    }
})
//  const  signUp=async ()=>{
//     let result=await axios.post("http://localhost:3000/users",{
//         name:name.value,
//         password:password.value,
//         email:email.value
//     })

//     console.log(result)

//     if(result.status==201){      //201 means that the post operation has Done successfuly
//         alert("sign up done")
//         localStorage.setItem('userInfo',JSON.stringify(result.data))
//        router.push('/')
//     }

//     else{
//         alert.warn('Can not sign up')
//     }

    
    
// }
 

</script>

<style >
*{
    padding: 0;
    margin: 0;
    font-family: 'Poppins',sans-serif;
    box-sizing: border-box;
}
.container{
    display: flex;
    justify-content: center;
    align-items: center;
}
.logo{
    width: 200px;
    margin-left: 200px;
    margin-right: 200px;
   
    
}

.sign h2{
    font-weight: 100;
    margin-bottom: 30px;
    margin-top:0;
    margin-left: 250px;
    margin-right: 200px;
}



.register input{
  width: 300px;
  height: 40px;
  padding-left: 20px;
  display:block;
  margin-bottom: 30px;
  margin-left: auto;
  margin-right: auto;
  border: 1px solid skyblue;     

}
.register button {
    font-size: 20px;
 font-weight: 200px;
  width: 300px;
  height: 40px;
  background-color: orange;
  border: 1px solid orange; 
  color: white;  
  cursor: pointer;
  margin-left: 150px; 
  border-radius: 2px;


}

.register p{
  text-align: center;
  margin-top: 20px;
}
</style>