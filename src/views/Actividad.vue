<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
    cuestionario: {
      tema: 'Plan de medios',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la medición de audiencias, el plan de medios, las promociones en el punto de venta y el material P.O.P.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!..',
      titulo_reprobado: 'VUELVA A INTENTARLO..',
      preguntas: [
        {
          id: 1,
          texto:
            'Una revista digital necesita estimar su audiencia. ¿Qué datos debe combinar?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Costos de impresión y distribución.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Visitas al sitio y número de suscriptores.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Precios de anuncios y descuentos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cantidad de anunciantes y campañas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Un portal registra visitas generadas automáticamente. ¿Qué puede alterar sus estadísticas?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Los expositores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Los suscriptores.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Los anunciantes.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Los bots.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Una campaña alcanza al 60 % de su público objetivo. ¿Qué variable expresa este porcentaje?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cobertura.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Frecuencia.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Costo por clic.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Presupuesto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            '¿Qué variable permite conocer la participación de un medio respecto a la audiencia?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Costo por mil.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Tasa de rebote.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Share de audiencia.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Páginas vistas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Una agencia compara medios según la presencia de su público objetivo en sus audiencias. ¿Qué variable utiliza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Costo por clic.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Coeficiente de afinidad.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Tasa de rebote.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Presupuesto total.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            '¿Qué variable contabiliza las exposiciones del público objetivo a un mensaje publicitario?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Suscriptores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Visitantes únicos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Páginas vistas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Impactos.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Una campaña obtiene 200 000 impactos en un mercado objetivo de 100 000 personas. ¿Cuál es su GRP?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '200.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: '20.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '50.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '100.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Un anuncio cuesta $300 000 y genera 60 000 impactos. ¿Cuál es su costo por mil (CPM)?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '$500.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '$3 000.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '$5 000.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: '$60 000.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            'Una empresa quiere conocer cuánto paga por cada clic en su anuncio. ¿Qué indicador debe consultar?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'GRP.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'CPC.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'CPM.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cobertura.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Los usuarios ingresan a una página de destino y salen sin interactuar. ¿Qué indicador registra este comportamiento?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Coeficiente de afinidad.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Costo por mil.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Frecuencia.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Tasa de rebote.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            '¿Qué indicador contabiliza las consultas de páginas de un sitio web durante un periodo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Páginas vistas.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Costo por clic.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Suscriptores.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cobertura.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Una agencia establece las fechas y horas de publicación de sus anuncios. ¿Qué elemento desarrolla?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Coeficiente de afinidad.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Medición de impactos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cronograma de medios.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Análisis de audiencias.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Una empresa necesita determinar los recursos monetarios destinados a la pauta. ¿Qué elemento debe definir?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cobertura.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Presupuesto.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Frecuencia.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Tasa de rebote.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Un supermercado reorganiza los productos para estimular su compra. ¿Qué técnica aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Medición de audiencias.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Publicidad radial.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Correo comercial.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Merchandising.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'Un fabricante ofrece incentivos a un distribuidor para impulsar la venta de sus productos. ¿Qué promoción realiza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Promoción del fabricante al distribuidor.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Promoción del distribuidor al consumidor.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Promoción del fabricante al consumidor.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Promoción del consumidor al distribuidor.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Una persona compara establecimientos antes de decidir dónde comprar. ¿Qué tipo de cliente representa?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Distribuidor.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Fabricante.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Shopper.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Buyer.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            'Un cliente ya se encuentra en el establecimiento y compara precios y ofertas. ¿Qué tipo de cliente es?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Shopper.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Buyer.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Fabricante.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Distribuidor.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'Un comercio necesita comunicar el precio promocional mediante un cartel. ¿Qué material P.O.P. corresponde?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Adhesivo de piso.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Expositor.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Hablador.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Póster de precios.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una marca desea destacar una oferta mediante una pieza pequeña ubicada en la estantería. ¿Qué material utiliza?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Hablador.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Adhesivo de piso.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cuña radial.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Póster de gran formato.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Una tienda necesita orientar a los compradores hacia una promoción mediante señalización sobre el suelo. ¿Qué recurso utiliza?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Hablador.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Póster de precios.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Adhesivo de piso.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Expositor.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Demuestra una adecuada comprensión del componente formativo.',
          mensaje_incorrecto:
            'Revise los contenidos del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión del componente formativo.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
