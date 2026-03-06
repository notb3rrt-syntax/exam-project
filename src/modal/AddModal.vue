<script>
export default {
    data() {
        return {
            addpic: "",
            addname: "",
            addaddress: "",
            adddes: "",
            editindex: "",  

 
        }
    },
    methods: {
        ADD() {
            this.$emit('addedStudent', this.addpic, this.addname, this.adddes, this.addaddress,)

        },
        Backmodal() {
            this.$emit('close');

        }

    }

}
</script>
<template>
    <section>
        <div @click="Backmodal" class="bg-black/40 h-screen w-full top-0 absolute fixed"></div>
        <div class=" absolute z-10 fixed bg-white/80 px-10 py-2 h-120 w-100 absolute top-0 ml-140 mt-30 border-2 ">
            <input v-model="addpic" class="text-lg rounded-sm h-15 w-full border-1" placeholder="Add IMG" type="text">
            <input v-model="addname" class="text-lg rounded-sm mt-2 h-15 w-full border-1" placeholder="Add name" type="text">
            <input v-model="addaddress" class="text-lg rounded-sm mt-2 h-15 w-full border-1" placeholder="Add Address"
                type="text">
            <input v-model="adddes" class="text-lg rounded-sm mt-2 h-50 w-full border-1 text-center"
                placeholder="Add Description" type="text" name="" id="">
            <button @click="ADD"
                class="h-10 w-20 text-white font-bold rounded-2xl ml-30 bg-black mt-5 hover:bg-white hover:text-black duration-500">ADD</button>

        </div>
    </section>





</template>