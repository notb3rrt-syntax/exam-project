<script>
import EditCard from './EditModal.vue';
import AddModal from './AddModal.vue';
export default {
    components: {
        EditCard,
        AddModal

    },
    data() {
        return {

            Students: [
                { id: 1, pic: 'https://i.pinimg.com/1200x/68/3e/cc/683eccf0173e8ad0759eea77a6d66724.jpg', name: 'Charles', des: 'Business Focus: "Detail-oriented Business Administration undergraduate pursuing a Bachelor’s degree. Actively involved in the campus Marketing Club to gain hands-on experience.', address: 'Tagum City' },
                { id: 2, pic: 'https://i.pinimg.com/736x/27/41/bb/2741bb40d25ee6e72a8cabc299674efa.jpg', name: 'Delmar', des: 'Engineering Focus: "Dedicated first-year Engineering student at [University] with a strong foundation in Mathematics and Physics. Eager to apply analytical skills to robotics."', address: 'Tagum City' },
                { id: 3, pic: 'https://i.pinimg.com/1200x/e3/d9/f4/e3d9f4bcd335b6145798d68724af80ee.jpg', name: 'Joy', des: 'Liberal Arts Focus: "Motivated English Literature major with a passion for creative writing. Leveraging a full-time academic immersion to contribute to university publications and develop ."', address: 'Tagum City' },
                { id: 4, pic: 'https://i.pinimg.com/736x/13/f0/bd/13f0bdd9fc7a37bc69bf303564904694.jpg', name: 'Andrea', des: 'Social & Personal Habits: This phase is marked by navigating newfound independence. Traditional students often balance a high need for social interaction with the pressure.', address: 'Tagum City' },
                { id: 5, pic: 'https://i.pinimg.com/736x/9f/ba/6f/9fba6fcc0f816042eaf1d464293bbdfa.jpg', name: 'Lean', des: 'Academic Identity: These students are often highly ambitious and future-focused. They treat education as their primary career, often dedicating 40+ hours a week to lectures and labs  .', address: 'Tagum City' },



            ],
            modal: false,
            index: "",
            Addmodal: false,




            editmodal: false,
            StudenttoEDit: "",

        }
    },
    methods: {
        Modals(Student, index) {
            this.modal = true
            this.pic = Student.pic
            this.des = Student.des
            this.name = Student.name


        },
        Backmodal() {
            this.modal = false;
            this.Addmodal = false;
            this.editmodal = false;

        },
        AddModalBtn() {
            this.Addmodal = true;
        },
        ADD(addpic, addname, adddes, addaddress) {
            if (this.pic !== "") {
                this.Students.push({ pic: addpic, name: addname, des: adddes, address: addaddress });
                this.Addmodal = false;
            } else {
                alert('Invalid ')
            }

        },
        EditCard(Student) {
            this.editmodal = true;
            this.StudenttoEDit = Student;
        },
        deleteStudentBtn(studentId) {
            let updatedStudents = [];
            if (confirm('Are you sure to delet this user?')) {
                for (let i = 0; i < this.Students.length; i++) {
                    if (this.Students[i].id !== studentId) {
                        updatedStudents.push(this.Students[i])
                    }
                }
                this.Students = updatedStudents;
            }

        },
        handleEditStudents(editpic, editname, editaddress, editdes, studentId) {
            if (editpic && editname) {
                for (let i = 0; i < this.Students.length; i++) {
                    if (this.Students[i].id === studentId) {
                        this.Students[i].pic = editpic;
                        this.Students[i].name = editname;
                        this.Students[i].address = editaddress;
                        this.Students[i].des = editdes;

                    }
                }
                this.editmodal = false;
            }

        }
    }

}

</script>

<template>
    <section class="h-screen w-full py-5 ">
        <div class="h-150 overflow-auto w-350 bg-black/60 rounded-sm px-2 py-2 ml-5">
            <div class="h-15 w-full bg-gray-800">
                <div class="flex">
                    <h1 class="py-5 px-19 text-white font-bold ml-7">Name:</h1>

 
                    <h1 class="py-5 px-19 text-white font-bold ml-197">Address:</h1>
                </div>

            </div>
            <div v-for="Student in Students"
                class=" hover:rouneded-r-2xl cursor-pointer mt-1 hover:mt-0 rounded-xs hover:bg-white/10  border-l-8 border-l-gray-700 flex justify-around py-2 gap-2 bg-white/30 border-b-1 rounded-br-2xl hover:border-b-8 duration-300 ">

                <img @click="Modals(Student, index)" class="h-15 w-15 rounded-full border-3" :src="Student.pic" alt="">
                <h1 class="py-5">Name:{{ Student.name }}</h1>
                <h1 class=" text-black  px-19  font-bold ml-210">{{ Student.address }}</h1>
                <button @click="EditCard(Student)"
                    class="h-10 w-20 border-1 text-black hover:bg-red-500 duration-500 rounded-sm hover:border-5 ">EDIT</button>
                <button @click="deleteStudentBtn(Student.id)"
                    class="h-10 w-10 border-1 rounded-full hover:bg-red-600 font-bold hover:scale-110 duration-500 hover:animate-pulse cursor-grab">X</button>


            </div>

        </div>
        <h1 @click="AddModalBtn"
            class=" fixed ml-358 cursor-pointer border-1 -rotate-90 top-140  h-10 w-30 bg-gray-300  text-center py-2 rounded-t-2xl hover:bg-black hover:text-white duration-500">
            Add Student</h1>

    </section>
    <section v-if="modal">

        <div @click="Backmodal" class="bg-black/40 h-screen w-full top-0 absolute fixed"></div>
        <div v-for="(Student, Index) in Students"
            class="backdrop-blur bg-white px-5 py-2 h-130 w-90 absolute top-0 ml-140 mt-30 border-5 fixed">
            <h1>{{ Student.id }}</h1>
            <img class="h-70 w-70 border-2" :src="pic" alt="">
            <h1 class="font-semibold">Name: <span class="font-bold">{{ name }}</span></h1>
            <h1 class="font-bold">{{ Student.address }}</h1>
            <p class="text-gray-800">{{ des }}</p>

        </div>


    </section>



    <EditCard v-if="editmodal" @close="Backmodal" @EditedStudent="handleEditStudents" :Student="StudenttoEDit" />
    <AddModal v-if="Addmodal" @close="Backmodal" @addedStudent="ADD" />
</template>