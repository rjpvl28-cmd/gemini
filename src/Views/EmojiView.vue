<template>
    <h1>Смайлы</h1>
        <ul>
        <li>
            <router-link :to="{name: 'Home'}"
            >На главную</router-link>
        </li>
    </ul>
    <input type="text" placeholder="Введите API" v-model="apiKey"> 
    <input 
    type="text" 
    v-model="film"
    placeholder="Введите название">
    <button 
        @click="sendFilm"
        :disabled="isloading"
    >
        Отправить
    </button>
    <h3>
        {{ result }}
    </h3>
</template>

<script>
    import axios from 'axios'
    export default {
        data() {
            return {
                film: '',
                result: '',
                isloading: false
            }
        },
        computed: {
            prompt() {
                
                return `Напиши 3 emodji, которые ассоциируются с фильмом "${this.film}". Напиши только emodji, без объяснений и всего лишнего`
            }
        },
        methods: {
            
            async sendFilm() {
                this.isloading = true;
                try {
                    const response = await axios.post(
                    `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key={this.apiKey}`,
                        {
                            "contents": [
                                {
                                    "parts": [
                                        {
                                            "text": this.prompt
                                        }
                                    ]
                                }
                            ]
                        }
                    )
                
                    this.result = response.data.candidates[0].content.parts[0].text 
                } catch(error) {
                    alert(error)
                }
                
                
                this.isloading = false
                
            }
        }
    }
</script>