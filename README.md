# Cableado estructurado y conmutación por VLAN

![ASIR · Cisco Packet Tracer · Ethernet · Wi-Fi](docs/images/tecnologias.svg)

La memoria distribuye el cableado de tres plantas y enlaza sus repartidores mediante fibra óptica. Los planos ubican las tomas y los equipos. Tres escenarios de Packet Tracer permiten estudiar por separado la configuración lógica.

<p align="center">
<img src="docs/images/distribucion.jpg" alt="Distribución de espacios" width="48%"> <img src="docs/images/puestos.jpg" alt="Distribución de puestos" width="48%">
</p>

_Planos originales de la memoria de cableado, páginas 7 y 9._

## Guía de los documentos

| Documento | Qué conviene observar |
|:---|:---|
| [Proyecto físico](Structured_Cabling_Projec_Two-Story%20Building.pdf) | La memoria de 27 páginas reúne planos, selección de materiales y presupuesto para voz, datos y cobertura inalámbrica. El enunciado parte de plantas de al menos 50 metros de lado y ocho estancias. |
| [Configuración inicial](Practica1Cisco/practica1cisco.pkt) | El escenario acompaña a la primera guía de switch. Compara la configuración existente con la descripción de los puertos del ejercicio. |
| [Segmentación](practica%202%20cisco/2.pkt) | La segunda guía propone las VLAN `red1` y `red2` y reparte los puertos entre ellas. La pertenencia lógica del puesto se configura en el switch. |
| [Ampliación](Anexo-RafaelOsunaVentura/anexo.pkt) | El anexo plantea VLAN de aulas en dos switches. Es útil para comprobar si las asignaciones se mantienen al pasar de un equipo a otro. |

**Material complementario** · [Anexo-RafaelOsunaVentura.pdf](Anexo-RafaelOsunaVentura/Anexo-RafaelOsunaVentura.pdf)

## Recorrido de lectura

```mermaid
flowchart TD
    A["Distribuidor del edificio"] -->|Fibra| B["Repartidor de planta 1"]
    A -->|Fibra| C["Repartidor de planta 2"]
    A -->|Fibra| D["Repartidor de planta 3"]
    B --> E["Cableado horizontal 1"]
    C --> F["Cableado horizontal 2"]
    D --> G["Cableado horizontal 3"]
    C --> H["Wi-Fi en la sala 3"]
```

## Cómo explorar la entrega

Abre cada `.pkt` con Cisco Packet Tracer y consulta el PDF de su misma carpeta. Conserva una copia del estado inicial. Para revisar el diseño físico basta el PDF principal. Los escenarios Cisco son prácticas independientes del plano.

### Caso de análisis

Elige dos puestos de la misma VLAN y dos de VLAN distintas. Compara su conectividad en modo simulación y registra el puerto de acceso y la VLAN de cada extremo. Para comunicar redes distintas hace falta una función de encaminamiento.

## Conciliación del diseño y el presupuesto

El nombre del PDF alude a dos plantas. La página 3 pide al menos dos plantas con lados de 50 m como mínimo y ocho estancias. La página 4 desarrolla tres plantas con ocho oficinas por planta y consigna 18,75 × 12,5 × 8,66 m. La escala del diseño y el requisito de longitud deben conciliarse antes de encargar material.

| Recuento de la página 10 | Por planta | Total de las tres plantas |
|:---|---:|---:|
| Rosetas | 14 | 42 |
| Cables de datos | 13 | 39 |
| Cable de categoría 6 | 440 m | 1.320 m |

El presupuesto de la página 27 suma 13.850,67 € en materiales y 1.920 € de mano de obra (120 h a 16 €/h), en total **15.770,67 €**. Las partidas distintas de las rosetas suman 13.845,72 €. La diferencia de 4,95 € equivale a una unidad. Falta la cantidad en esa línea, por lo que queda pendiente justificar cómo se presupuestan las 42 rosetas.

La segunda práctica Cisco asigna el puerto 1 a `red1`, el 2 a `red2` y el 3 al enlace. El anexo usa VLAN 2 para el aula 1 y VLAN 3 para el aula 2. Son ejercicios distintos y no aportan una correspondencia directa con las tomas de las oficinas.

## Verificación y límites

Se contrastaron los planos y el presupuesto en cuatro PDF de la colección. Se comprobaron tres archivos .pkt distintos por su contenido binario. Packet Tracer no estaba disponible para abrirlos.

**Próximo paso.** Revisar las dimensiones y la partida de rosetas. Comprobar la conectividad y la configuración de los puertos en Packet Tracer.

---

Proyecto de cableado en equipo y prácticas Cisco de Rafael Osuna Ventura. La memoria identifica a los participantes · [Licencia](LICENSE)
