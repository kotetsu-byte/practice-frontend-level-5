<template>
    <div class="create">
        <h1>Изменить дело</h1>
        <form @submit.prevent="save">
            <label for="">Название</label>
            <input type="text" v-model="name"><br>
            <label for="">Описание</label>
            <input type="text" v-model="description"><br>
            <button type="submit">Сохранить</button>
        </form>
    </div>
</template>

<script>
export default {
    props: {
        id: {type: Number, required: true}
    },
    data() {
        return {
            name: '',
            description: '',
            done: null,
        }
    },
    methods: {
        display() {
            let jobs = JSON.parse(localStorage.getItem('jobs'))
            let job = jobs.find(item => item.id == this.id)
            this.name = job.name
            this.description = job.description
            this.done = job.done
        },
        save() {
            let jobs = JSON.parse(localStorage.getItem('jobs'))
            jobs = jobs.filter(item => item.id != this.id)
            let job = {
                id: this.id,
                name: this.name,
                description: this.description,
                done: this.done
            }
            jobs.push(job)
            localStorage.setItem('jobs', JSON.stringify(jobs))
            this.$router.push('/')
        }
    },
    mounted() {
        this.display()
    }
}
</script>

<style scoped>
input {
    resize: none;
    padding: 10px 20px;
    border-radius: 10px;
    margin: 10px;
}
button {
    background-color: none;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
    border-radius: 10px;
}
</style>