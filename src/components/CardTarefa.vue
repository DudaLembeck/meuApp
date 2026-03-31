
<template>

 <IonCard>

 <IonCardContent>

 <IonItem lines='none'>

 <IonIcon slot='start'
 :icon='props.tarefa.feita ? checkmarkCircle : ellipseOutline'
 :color='props.tarefa.feita ? "success" : "medium"'
 @click='emit("concluir", props.tarefa.id)' />

 <IonLabel :style='props.tarefa.feita ? "text-decoration:linethrough" : ""'>
 {{ props.tarefa.texto }}

 </IonLabel>

 <IonButton slot='end' fill='clear' color='danger'
 @click='emit("remover", props.tarefa.id)'>

 <IonIcon :icon='trashOutline' />

 </IonButton>

 </IonItem>

 </IonCardContent>

 </IonCard>
</template>

<script setup lang='ts'>

    import { IonIcon } from '@ionic/vue'
    import {
    checkmarkCircle, trashOutline, ellipseOutline
    } from 'ionicons/icons'

    interface Tarefa { id: number; texto: string; feita: boolean }
    const props = defineProps<{ tarefa: Tarefa }>()
    const emit = defineEmits<{
    remover: [id: number]
    concluir: [id: number]
    }>()



</script>