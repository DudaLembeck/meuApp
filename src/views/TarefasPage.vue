<template>
  <IonPage>
    <IonHeader>
      <IonToolbar>
        <IonButtons slot="start">
          <IonBackButton defaultHref="/home" />
        </IonButtons>
        <IonTitle>Tarefas</IonTitle>
      </IonToolbar>
    </IonHeader>

    <ion-button id="btn" @click='router.push("/home")'>
      VOLTAR
    </ion-button>
 
    <IonContent class="ion-padding">
      <IonCard>
        <IonCardHeader>
          <IonCardTitle>Nova Tarefa</IonCardTitle>
        </IonCardHeader>
 
        <IonCardContent>
          <IonItem>
            <IonInput
              v-model="novaTarefa"
              placeholder="Digite uma nova tarefa"
            />
          </IonItem>
 
          <IonButton expand="block" @click="adicionarNova">
            <IonIcon slot="start" :icon="addOutline" />
            Adicionar
          </IonButton>
        </IonCardContent>
      </IonCard>
 
      <IonCard>
        <IonCardHeader>
          <IonCardTitle>Buscar e filtrar</IonCardTitle>
        </IonCardHeader>
 
        <IonCardContent>
          <IonItem>
            <IonInput
              v-model="busca"
              placeholder="Buscar tarefa"
            />
          </IonItem>
 
          <IonSegment v-model="filtroAtivo">
            <IonSegmentButton value="todas">
              <IonLabel>Todas</IonLabel>
            </IonSegmentButton>
 
            <IonSegmentButton value="pendentes">
              <IonLabel>Pendentes</IonLabel>
            </IonSegmentButton>
 
            <IonSegmentButton value="feitas">
              <IonLabel>Feitas</IonLabel>
            </IonSegmentButton>
          </IonSegment>
 
          <p>Pendentes: {{ totalPendentes }}</p>
        </IonCardContent>
      </IonCard>
 
      <p v-if="filtradas.length === 0">
        Nenhuma tarefa encontrada.
      </p>
 
      <CardTarefa
        v-for="tarefa in filtradas"
        :key="tarefa.id"
        :tarefa="tarefa"
        @remover="remover"
        @concluir="concluir"
      />
    </IonContent>
  </IonPage>
</template>

<script setup lang="ts">
import router from '@/router';
import { IonContent, IonButtons, IonBackButton, IonLabel, IonHeader, IonPage, IonTitle, IonToolbar, IonButton, IonInput, IonItem, IonCard, IonCardContent, IonCardHeader, IonCardTitle, IonSegment, IonSegmentButton  } from '@ionic/vue'; 
import { IonIcon } from '@ionic/vue'
import {
addOutline, 
} from 'ionicons/icons'

import { ref } from 'vue' 
import { useTarefas } from '../composables/useTarefas'
import CardTarefa from "../components/CardTarefa.vue";
 
const {
  busca,
  filtroAtivo,
  filtradas,
  totalPendentes,
  adicionar,
  remover,
  concluir
} = useTarefas()
 
const novaTarefa = ref('')
 
function adicionarNova() {
  adicionar(novaTarefa.value)
  novaTarefa.value = ''
}

</script>

<style scoped >
.botao-eliminar {
  margin-left: 50px;
}

</style>