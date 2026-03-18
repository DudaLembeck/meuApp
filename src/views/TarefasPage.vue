<template>

  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tarefas</ion-title>
        </ion-toolbar>
      </ion-header>

     <ion-button   @click='router.push("/home")'>
        Voltar 
      </ion-button>

<ion-card>
  <IonCardHeader>
     <IonCardTitle>Digite sua Tarefa</IonCardTitle>
  </IonCardHeader>
  <IonCardContent>
    <ion-input label="Digite a Tarefa"  v-model="tarefa">

     </ion-input>
     <ion-button @click="AdicionarTarefa()" color="success">
      Adicionar Tarefa
      <ion-icon :icon="addOutline"></ion-icon>
     </ion-button>
</IonCardContent>
</ion-card>

<ion-card>
  <IonCardHeader>
     <IonCardTitle>Aqui estão suas Tarefas</IonCardTitle>
  </IonCardHeader>

  <IonCardContent>
    <ion-list>
      <ion-item v-for="(t, index) in tarefas" :key="index">
        {{ t }}

         <div class="botao-eliminar">
          <ion-button color="danger"  @click="apagarTarefa(index)"> Apagar 
             <ion-icon :icon="trashOutline"></ion-icon>
          </ion-button>
        </div>
      </ion-item>
    </ion-list>
  </IonCardContent>
</ion-card>
     <p v-if="tarefas.length === 0"> Sem tarefas no momento!</p>

 </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import router from '@/router';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButton, IonInput, IonList, IonItem, IonCard, IonCardContent, IonCardHeader, IonCardTitle  } from '@ionic/vue'; 
import { IonIcon } from '@ionic/vue'
import {
addOutline, trashOutline,
} from 'ionicons/icons'

import { ref } from 'vue' 
const tarefa = ref("")
const tarefas = ref<string[]>([])


function apagarTarefa(index:number) {
  tarefas.value.splice(index, 1)
}

function AdicionarTarefa() {
  if (tarefa.value.trim() === "") return

  tarefas.value.push(tarefa.value)
  tarefa.value = ""
}




</script>

<style scoped >
.botao-eliminar {
  margin-left: 50px;
}

</style>