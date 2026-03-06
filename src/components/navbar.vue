<script>
import Home from './Home.vue';
import ManageStudents from '../modal/ManageStudents.vue';


export default {
    components: {
        Home,
        ManageStudents,
     
       


    },
    data() {
        return {
            home: false,
            Student: false,
            modal: false,

        }

    },
    methods: {
        manageStudent() {
            this.home = false
            this.Student = true

        },
        Home() {
            this.home = true;
            this.Student = false;

        }


    }
}


</script>
<template>
    <header>
        <nav class="h-20 w-full bg-gray-500 py-5">
            <div class="flex gap-5 justify-center hover">
                <button @click="Home"
                    class="h-10 border-5 w-20 rounded-xl border-gray-800 hover:font-semibold hover:border-1 duration-500 hover:text-xl">Home</button>
                <button @click="manageStudent"
                    class="h-10 border-5 w-35 border-gray-800 hover:font-semibold  rounded-xl hover:border-1 duration-500 hover:text-lg">Manage-Student</button>
            </div>
        </nav>
    </header>




  
    <ManageStudents v-if="Student" />
   

</template>