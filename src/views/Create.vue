<template>
    <div class="create">
        <h1>Создать дело</h1>
        <form @submit.prevent="save">
            <label for="">Название </label>
            <input type="text" v-model="name"><br>
            <label for="">Описание </label>
            <input type="text" v-model="description"><br>
            <button type="submit">Сохранить</button>
        </form>
    </div>
</template>

<script>
export default {
    data() {
        return {
            id: 1,
            name: '',
            description: '',
            done: false,
        }
    },
    methods: {
        save() {
            let jobs = JSON.parse(localStorage.getItem('jobs'))
            if(jobs) {
                this.id = jobs.length + 1
            }
            let job = {
                id: this.id,
                name: this.name,
                description: this.description,
                done: this.done
            }
            if(!jobs) {
                jobs = []
            }
            jobs.push(job)
            localStorage.setItem('jobs', JSON.stringify(jobs))
            this.$router.push('/')
        }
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