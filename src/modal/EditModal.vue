<script>
export default{
    props: {
        Student: {id:"", pic:'', name: "", des: '', address: ""}
    },
    data (){
        return{
            editpic:"",
            editname: "",
            editaddress: "",
            editdes: "",


        }
    },
    methods:{
        Backmodal(){
            this.$emit('close');      
        },
       editcardbtn(){
        this.$emit('EditedStudent', this.editpic, this.editname, this.editaddress, this.editdes, this.Student.id)
       }


    },
    mounted(){
        if(this.Student){
            this.editpic = this.Student.pic;
            this.editname = this.Student.name;
            this.editaddress = this.Student.address;
            this.editdes = this.Student.des;
        }
    }
    

}
</script>
<template>
     <section>
        <div @click="Backmodal" class="bg-black/40 h-screen w-full top-0 absolute fixed"></div>
        
        <div class=" absolute z-10 fixed bg-white/80 px-10 py-2 h-120 w-100 absolute top-0 ml-140 mt-30 border-2 ">
            <h1>{{ Student.id }}</h1>
            <input v-model="editpic" class="rounded-sm h-15 w-full border-1"  type="text">
            <input v-model="editname" class="rounded-sm mt-2 h-15 w-full border-1"  type="text">
            <input v-model="editaddress" class="rounded-sm mt-2 h-15 w-full border-1" 
                type="text">
            <input v-model="editdes" class="rounded-sm mt-2 h-50 w-full border-1 text-center"
                 type="text" name="" id="">
            <button @click="editcardbtn"
                class="h-10 w-20 text-white font-bold rounded-2xl ml-30 bg-black mt-5 hover:bg-white hover:text-black duration-500">Edit</button>

        </div>
    </section>
      

       

    
</template>