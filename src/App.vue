<script setup>
import { ref, computed, onMounted , watch} from 'vue';


const entered = ref([]);
const notentered = ref([]);
const late = ref([]);
const people = ref([]);

const copy_text = ref('Копировать');

const isDark = ref(true);


watch([entered, notentered, late], () => {
  localStorage.setItem('entered', JSON.stringify(entered.value));
  localStorage.setItem('notentered', JSON.stringify(notentered.value));
  localStorage.setItem('late', JSON.stringify(late.value));
}, { deep: true });

function toggleTheme() {
  isDark.value = !isDark.value;
  const theme = isDark.value ? 'dark' : 'light';
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem('theme', theme);
};

onMounted(() => {
  const savedTheme = localStorage.getItem('theme');
  // Проверяем, стоит ли у пользователя светлая тема в системе
  const systemPrefersLight = window.matchMedia('(prefers-color-scheme: light);').matches

  if (savedTheme === 'light' || (!savedTheme && systemPrefersLight)) {
    // Включаем светлую, если она сохранена ИЛИ если пользователь зашел впервые со светлой ОС
    isDark.value = false;
    document.documentElement.setAttribute('data-theme', 'light');
  } else {
    // Во всех остальных случаях включаем темную
    isDark.value = true;
    document.documentElement.setAttribute('data-theme', 'dark');
  };

  // --- Загрузка сохраненных списков ---
  const savedEntered = localStorage.getItem('entered');
  const savedNotEntered = localStorage.getItem('notentered');
  const savedLate = localStorage.getItem('late');

  if (savedEntered) entered.value = JSON.parse(savedEntered);
  if (savedNotEntered) notentered.value = JSON.parse(savedNotEntered);
  if (savedLate) late.value = JSON.parse(savedLate);
});

function sorted() {
  const sortFn = (a, b) => a.localeCompare(b, 'ru');

  late.value.sort(sortFn);
  entered.value.sort(sortFn);
  notentered.value.sort(sortFn);
}
function post(){
  const text = String(people.value || '');
  const lines = text.split(/\r?\n/);

  lines.forEach((line) => {
    const fio = line.trim().replace(/\s+/g, ' ');
    if(fio){
      notentered.value.push(fio);
    };
  });
}
function copy() {
  const text = document.querySelector('#copy-text').innerText;
  navigator.clipboard.writeText(text);
  copy_text.value = 'Скопировано';
  setTimeout(() => {
    copy_text.value = 'Копировать';
  }, 2000);
};

function alllate(){
  late.value.push(...notentered.value.splice(0));
  late.value.push(...entered.value.splice(0));
};
function allarived(){
  entered.value.push(...notentered.value.splice(0));
  entered.value.push(...late.value.splice(0));
};
function allnotarived(){
  notentered.value.push(...entered.value.splice(0));
  notentered.value.push(...late.value.splice(0));
};


</script>


<template>
  <header>
    <button @click="toggleTheme">Switch theme ({{ isDark ? 'Dark' : 'Light' }})</button>
    <button @click="sorted">Отсортировать</button>

  </header>
  <div>
    <h1>Добавить человека</h1>
    <textarea  v-model="people" placeholder="Введите список ФИО через enter" ></textarea><br><button @click="post">Добавить</button>
  </div>
  <div>
    <button @click="allarived">Отметить, что все пришли</button>
    <button @click="allnotarived">Отметить, что все не пришли</button>
    <button @click="alllate">Отметить, что все опоздали</button>
  </div>
  <div class="inlineflex">
    <div class="category">
      <h1>Не Пришли:</h1>
        <ol>
          <p v-show="notentered.length === 0">Нету</p>
          <template v-for="(mess, index) in notentered" :key="index">
              <li >{{ mess}}</li>
              <button v-on:click=" entered.push(...notentered.splice(index, 1)) ">Пришел</button>
              <button v-on:click=" late.push(...notentered.splice(index, 1)) ">Опоздал</button>
              <button v-on:click="notentered.splice(index, 1)">Удалить</button>
          </template>
          <br><br>
        </ol>
    </div>
    <div class="category">
      <h1>Пришли:</h1>
        <ol>
          <p v-show="entered.length === 0">Нету</p>
          <template v-for="(mess, index) in entered" :key="index">
              <li >{{ mess}}</li>
              <button v-on:click=" notentered.push(...entered.splice(index, 1)) ">не пришел</button>
              <button v-on:click=" late.push(...entered.splice(index, 1)) ">Опоздал</button>
              <button v-on:click="entered.splice(index, 1)">Удалить</button>
          </template>
          <br><br>
        </ol>
    </div>
    <div class="category">
      <h1>Опоздали:</h1>
      <ol>
        <p v-show="late.length === 0">Нету</p>
        <template v-for="(mess, index) in late" :key="index">
            <li >{{ mess}}</li>
            <button v-on:click=" entered.push(...late.splice(index, 1)) ">Пришел</button>
            <button v-on:click=" notentered.push(...late.splice(index, 1)) ">Не пришел</button>
            <button v-on:click="late.splice(index, 1)">Удалить</button>
        </template>
        <br><br>
      </ol>
    </div>
  </div>
  <div id="copy-block">
    <button @click="copy" id="copy_button">{{ copy_text }}</button>
    <div id="copy-text"> 
      <p>Не пришли:</p>
      <p v-show="notentered.length === 0">Нету</p>
      <ol>
        <template v-for="(mess, index) in notentered" :key="index">
            <li >{{ mess}}</li>
        </template>
      </ol>
      <p>Опоздали:</p>
      <p v-show="late.length === 0">Нету</p>
      <ol>
        <template v-for="(mess, index) in late" :key="index">
          <li >{{ mess}}</li>
        </template>     
      </ol>
      <p>Пришли:</p>
      <p v-show="entered.length === 0">Нету</p>
      <ol>
        <template v-for="(mess, index) in entered" :key="index">
            <li >{{ mess}}</li>
        </template>
      </ol>
    </div>
  </div>
</template>

<style >
.inlineflex{
  text-align: center;
}

:root{
  --bg: #101922;
  --white: white;
  --button: #1E3250;
  --black: black; /* Not used */
  --bg_accent: #1E2530;
}
body,html,#app{
  background-color: var(--bg);
  color: var(--white);
}
textarea,#copy-block{
  width: 100%;             /* Занимает всю доступную ширину контейнера */
  max-width: 800px;        /* Но не шире 800px на больших экранах */
  min-height: 120px;       /* Удобная стартовая высота для ввода списка */
  padding: 12px 16px;      /* Внутренние отступы, чтобы текст не лип к краям */
  box-sizing: border-box;  /* Чтобы padding не раздувал ширину больше 800px */
  border: 2px solid var(--white);
  resize: vertical;  
  background-color: var(--bg_accent);
  border-radius: 12px;
  color: var(--white);
}
#copy-block{
  margin: 0 auto;
}
button{
  -webkit-user-select: none; /* Для Safari и старого Chrome */
  user-select: none;         /* Для всех современных браузеров */
  background-color: var(--button);
  border: none;
  padding: 8px;
  border-radius: 12px;
  margin: 4px 3px;
  color:var(--white);
}
:root[data-theme="light"] {
  --bg: #edeef2;
  --white: black;
  --button: #18d9e7;
  --bg_accent: white;
}
header{
  position: sticky;
  top: 0 ;
}
.category{
  max-width: 400px;
  display: inline-block;
  vertical-align: top;
  margin: 0 20px;
}
ol {
  text-align: left;
}

#copy_button{
  display: block;
  margin-left: auto;
}

</style>
