<template>
    <div class="main-wrapper">
        <h1 style="color:brown;">Skibidi toilet</h1>
        <form @submit.prevent="showAlert">
            <div class="form-group">
                <label>Name:</label>
                <input type="text" v-model="name_input" placeholder="enter your name here">
            </div>

            <div class="form-group">
                <label>LastName:</label>
                <input type="text" v-model="sur_input" placeholder="enter your last name here">
            </div>

            <div>    
                <button type="submit">
                    skibidi
                </button>
            </div>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const name_input = ref('');
const sur_input = ref('');
const showAlert = () => {
    alert('Welcome ' + name_input.value);
}
</script>

<style scope>
    .main-wrapper{
        margin: 40px auto;
        border-radius: 20px;
        max-width:450px;
        padding: 30px;
        background-color: wheat;
        box-shadow: 12px;
        font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
        }
    h1{
        font-size: large;
        font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif 
    }
    .form-group{
        margin-bottom: 20c auto;
        border-radius: 20px;
        padding: 30px;
        background-color: antiquewhite;
    }
</style>