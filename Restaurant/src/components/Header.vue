<template>
    <header>
        
        <a href="#" class="logo">Restaurant</a>
        <div class="nav">
        
        <a href="#">Home</a>
        <a href="#">Add Restaurant</a>
        <a href="#">Update Restaurant</a>
       <a @click="logout" href="#">Logout→</a>
    </div>
    </header>
    
    
</template>

<script setup>
import { useRouter } from 'vue-router';

const router=useRouter()

const logout=()=>{
    console.log('logout');
    localStorage.clear()
    router.push('/login')

}

</script>

<style scoped>


*{

   
    box-sizing:border-box;
    scroll-behavior: smooth;

}
header {
 background-image: linear-gradient(orange,skyblue);
 width:100%;
 position: fixed;
 z-index:999;
 display:flex;
 justify-content: space-between;
 align-items: center;
 padding:20px 
}


header .logo{
    text-decoration: none;
    color:rgb(178, 244, 250) ;
    text-transform: capitalize;
    font-weight: 700;
    font-size: 1.8em;
   
}

.nav a{
    text-decoration: none;
    color:rgb(181, 80, 3) ;
   
    font-weight: 500;
    font-size: 1.1em;
    margin-left:20px ;
    min-width: 50px;
    padding:10px;
    border-radius: 20px;
   
  
}
.nav a:hover{
    background: orange;
    color:#fff
}


 @media (max-width: 968px) {
            .nav {
                position: fixed;
                top: 70px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 70px);
             
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 30px;
                transition: all 0.5s ease;
            }

            .nav.active {
                left: 0;
            }

            .nav a {
                margin: 15px 0;
                font-size: 1.2em;
                width: 80%;
                text-align: center;
            }

           

            

             

            
        }

        @media (max-width: 480px) {
            header {
                padding: 10px 5%;
            }

            header .logo {
                font-size: 1.5em;
            }

            .nav a {
                font-size: 1em;
                padding: 8px 12px;
            }
        }

</style>