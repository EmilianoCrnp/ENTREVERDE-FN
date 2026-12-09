# ENTREVERDE

**Reconfiguración paisajística de la Universidad Marista**

> *Del espacio residual al paisaje habitable.*

Presentación web (scrollytelling) del proyecto ENTREVERDE: el desarrollo del proyecto y, al final, el proyecto realizado en recorridos de render que avanzan con el scroll, de la mañana a la noche.

**Ver la presentación:** https://emilianocrnp.github.io/ENTREVERDE-FN/

---

## El proyecto

ENTREVERDE transforma un espacio residual en un núcleo de convivencia y bienestar universitario. La intervención se ubica en el jardín entre dos edificios principales de la Universidad Marista de la Ciudad de México, campus Tláhuac, que hoy funciona como espacio de ventilación e iluminación natural.

- **Enfoque:** paisajismo, habitabilidad, convivencia, descanso y aprovechamiento ambiental.
- **Criterios de diseño:** identidad paisajística mexicana, vegetación regional y bajo impacto constructivo.
- **Usuarios:** estudiantes, docentes, personal administrativo y personal de servicios y mantenimiento.

### Seis estrategias, un jardín

1. **Reconfiguración topográfica:** desniveles que crean distintas plataformas y áreas de estancia.
2. **Diseño vegetal:** especies nativas o adaptadas a las condiciones de la zona.
3. **Integración del agua:** un camino de agua como recorrido paisajístico y sensorial.
4. **Mobiliario adaptado:** bancas, superficies de trabajo y elementos de descanso.
5. **Conectividad espacial:** senderos que articulan los accesos y las zonas.
6. **Bajo mantenimiento:** aprovechar la infraestructura existente sin una intervención invasiva.

### La encuesta (34 respuestas)

- Las principales dificultades al usar los espacios comunes son los asientos incómodos (67.6 %) y la falta de sombra (61.8 %).
- Las prioridades para mejorar son asientos cómodos y suficientes (91.2 %), sombra (82.4 %) y protección ante la lluvia (79.4 %).
- El 76.4 % está a favor de habilitar el jardín conservando las áreas verdes.
- Participaron principalmente estudiantes (94.1 %), así que los resultados describen sobre todo la percepción estudiantil.

### Paleta vegetal

Lavanda, duranta, salvia mexicana, garambullo, biznaga ganchuda, biznaga ondulada, chilayo y maguey pulquero.

### Proyecto realizado

Cinco recorridos renderizados en D5 Render: una introducción, el recorrido principal, el día en planta, las estancias y la plaza bajo el puente.

---

## Equipo

- Ilse Sevilla Guerra
- Marco A. Corona Peña
- Daniela R. Cisneros Marín
- Gabriel Rodríguez Martínez

Universidad Marista de la Ciudad de México, campus Tláhuac · Arquitectura · Emprendedor Marista

*4 entidades, una obra.*

---

## Sobre el sitio

- Es una sola página (`index.html`) sin pasos de instalación.
- Las animaciones usan [GSAP](https://gsap.com/) con ScrollTrigger. El scroll controla una sola línea de tiempo: si dejas de hacer scroll, la animación se detiene donde la dejaste.
- Los recorridos son videos en 1080p cuyo avance depende del scroll. Cada video se descarga completo a memoria para que buscar cualquier cuadro sea instantáneo.
- Se navega con el scroll, con las flechas del teclado, la barra espaciadora o el menú superior (Inicio · Desarrollo · Proyecto realizado · Equipo).
- En celular, o con la opción de reducir movimiento activada, se muestra como un documento continuo.

### Estructura

```
index.html        la presentación completa
img/              fotografías, dibujos y fichas de especies
renders/          renders y la imagen para compartir el link
video/            los cinco recorridos y sus portadas
```

### Recomendaciones para presentar

- La página necesita conexión a internet, porque las tipografías y las animaciones se cargan en línea.
- Los videos suman unos 136 MB. Conviene abrir la página unos minutos antes para que se descarguen y los recorridos vayan fluidos desde el inicio.
