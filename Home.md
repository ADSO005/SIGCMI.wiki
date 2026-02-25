<html>
<body>
<!--StartFragment--><h1 data-start="227" data-end="240">🏥 SIGCMI</h1>
<h1 data-start="241" data-end="302">Sistema Integral de Gestión de Citas Médicas Inteligentes</h1>
<hr data-start="304" data-end="307">
<h2 data-start="309" data-end="330">📌 1. Introducción</h2>
<p data-start="332" data-end="429">SIGCMI es una plataforma web/móvil para la gestión integral de citas médicas en centros de salud.</p>
<p data-start="431" data-end="450">El sistema permite:</p>
<ul data-start="452" data-end="732">
<li data-start="452" data-end="475">
<p data-start="454" data-end="475">Registro de pacientes</p>
</li>
<li data-start="476" data-end="496">
<p data-start="478" data-end="496">Gestión de médicos</p>
</li>
<li data-start="497" data-end="531">
<p data-start="499" data-end="531">Administración de especialidades</p>
</li>
<li data-start="532" data-end="578">
<p data-start="534" data-end="578">Agenda médica con disponibilidad por horario</p>
</li>
<li data-start="579" data-end="597">
<p data-start="581" data-end="597">Reserva de citas</p>
</li>
<li data-start="598" data-end="628">
<p data-start="600" data-end="628">Cancelación y reprogramación</p>
</li>
<li data-start="629" data-end="655">
<p data-start="631" data-end="655">Historial clínico básico</p>
</li>
<li data-start="656" data-end="691">
<p data-start="658" data-end="691">Panel administrativo con métricas</p>
</li>
<li data-start="692" data-end="732">
<p data-start="694" data-end="732">Notificaciones automáticas (simuladas)</p>
</li>
</ul>
<hr data-start="734" data-end="737">
<h2 data-start="739" data-end="769">🎯 2. Objetivo del Proyecto</h2>
<p data-start="771" data-end="842">Desarrollar un sistema robusto con arquitectura en N-Capas que permita:</p>
<ul data-start="844" data-end="984">
<li data-start="844" data-end="877">
<p data-start="846" data-end="877">Separación de responsabilidades</p>
</li>
<li data-start="878" data-end="903">
<p data-start="880" data-end="903">Seguridad basada en JWT</p>
</li>
<li data-start="904" data-end="933">
<p data-start="906" data-end="933">Control de acceso por roles</p>
</li>
<li data-start="934" data-end="961">
<p data-start="936" data-end="961">Manejo de datos sensibles</p>
</li>
<li data-start="962" data-end="984">
<p data-start="964" data-end="984">Escalabilidad futura</p>
</li>
</ul>
<hr data-start="986" data-end="989">
<h2 data-start="991" data-end="1025">🏗️ 3. Arquitectura del Sistema</h2>
<h3 data-start="1027" data-end="1064">Modelo Cliente-Servidor (N-Capas)</h3>
<ol data-start="1066" data-end="1328">
<li data-start="1066" data-end="1129">
<p data-start="1069" data-end="1093"><strong data-start="1069" data-end="1093">Capa de Presentación</strong></p>
<ul data-start="1097" data-end="1129">
<li data-start="1097" data-end="1129">
<p data-start="1099" data-end="1129">Frontend Web (React / Angular)</p>
</li>
</ul>
</li>
<li data-start="1131" data-end="1194">
<p data-start="1134" data-end="1153"><strong data-start="1134" data-end="1153">Capa de Negocio</strong></p>
<ul data-start="1157" data-end="1194">
<li data-start="1157" data-end="1194">
<p data-start="1159" data-end="1194">Backend API REST (Node.js / Python)</p>
</li>
</ul>
</li>
<li data-start="1196" data-end="1253">
<p data-start="1199" data-end="1223"><strong data-start="1199" data-end="1223">Capa de Persistencia</strong></p>
<ul data-start="1227" data-end="1253">
<li data-start="1227" data-end="1253">
<p data-start="1229" data-end="1253">Base de Datos PostgreSQL</p>
</li>
</ul>
</li>
<li data-start="1255" data-end="1328">
<p data-start="1258" data-end="1280"><strong data-start="1258" data-end="1280">Servicios Externos</strong></p>
<ul data-start="1284" data-end="1328">
<li data-start="1284" data-end="1328">
<p data-start="1286" data-end="1328">Servicio de Notificaciones (SMTP simulado)</p>
</li>
</ul>
</li>
</ol>
<hr data-start="1330" data-end="1333">
<h2 data-start="1335" data-end="1367">🧱 4. Componentes Principales</h2>
<ul data-start="1369" data-end="1577">
<li data-start="1369" data-end="1388">
<p data-start="1371" data-end="1388">Autenticación JWT</p>
</li>
<li data-start="1389" data-end="1411">
<p data-start="1391" data-end="1411">Gestión de Pacientes</p>
</li>
<li data-start="1412" data-end="1432">
<p data-start="1414" data-end="1432">Gestión de Médicos</p>
</li>
<li data-start="1433" data-end="1460">
<p data-start="1435" data-end="1460">Gestión de Especialidades</p>
</li>
<li data-start="1461" data-end="1479">
<p data-start="1463" data-end="1479">Gestión de Citas</p>
</li>
<li data-start="1480" data-end="1505">
<p data-start="1482" data-end="1505">Historial Médico Básico</p>
</li>
<li data-start="1506" data-end="1532">
<p data-start="1508" data-end="1532">Dashboard Administrativo</p>
</li>
<li data-start="1533" data-end="1548">
<p data-start="1535" data-end="1548">Base de Datos</p>
</li>
<li data-start="1549" data-end="1577">
<p data-start="1551" data-end="1577">Servicio de Notificaciones</p>
</li>
</ul>
<hr data-start="1579" data-end="1582">
<h2 data-start="1584" data-end="1613">👥 5. Equipo de Desarrollo</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Integrante | Rol | Responsabilidades
-- | -- | --
Integrante 1 | Full Stack | Arquitectura general e integración
Integrante 2 | Frontend | Diseño UI y consumo de API
Integrante 3 | Backend | API REST, seguridad y lógica
Integrante 4 | Analista | Requisitos y diagramas UML
Integrante 5 | Full Stack | Base de datos y despliegue

</div></div>
<hr data-start="1996" data-end="1999">
<h2 data-start="2001" data-end="2027">🔐 6. Roles del Sistema</h2>
<ul data-start="2029" data-end="2064">
<li data-start="2029" data-end="2039">
<p data-start="2031" data-end="2039">Paciente</p>
</li>
<li data-start="2040" data-end="2048">
<p data-start="2042" data-end="2048">Médico</p>
</li>
<li data-start="2049" data-end="2064">
<p data-start="2051" data-end="2064">Administrador</p>
</li>
</ul>
<hr data-start="2066" data-end="2069">
<h2 data-start="2071" data-end="2099">📊 7. Diagramas Incluidos</h2>
<ul data-start="2101" data-end="2292">
<li data-start="2101" data-end="2127">
<p data-start="2103" data-end="2127">Diagrama de Arquitectura</p>
</li>
<li data-start="2128" data-end="2153">
<p data-start="2130" data-end="2153">Diagrama de Componentes</p>
</li>
<li data-start="2154" data-end="2178">
<p data-start="2156" data-end="2178">Diagrama de Despliegue</p>
</li>
<li data-start="2179" data-end="2199">
<p data-start="2181" data-end="2199">Diagrama de Clases</p>
</li>
<li data-start="2200" data-end="2231">
<p data-start="2202" data-end="2231">Modelo Entidad-Relación (MER)</p>
</li>
<li data-start="2232" data-end="2267">
<p data-start="2234" data-end="2267">Diagrama de Contexto (C4 Nivel 1)</p>
</li>
<li data-start="2268" data-end="2292">
<p data-start="2270" data-end="2292">Diagramas de Secuencia</p>
</li>
</ul>
<p data-start="2294" data-end="2320">Todos los diagramas deben:</p>
<ul data-start="2322" data-end="2421">
<li data-start="2322" data-end="2340">
<p data-start="2324" data-end="2340">Estar explicados</p>
</li>
<li data-start="2341" data-end="2375">
<p data-start="2343" data-end="2375">Coincidir con el modelo de datos</p>
</li>
<li data-start="2376" data-end="2421">
<p data-start="2378" data-end="2421">Tener coherencia con el código implementado</p>
</li>
</ul>
<hr data-start="2423" data-end="2426">
<h2 data-start="2428" data-end="2459">📌 8. Requisitos Funcionales</h2>
<ul data-start="2461" data-end="2751">
<li data-start="2461" data-end="2489">
<p data-start="2463" data-end="2489">RF-01 Registro de Paciente</p>
</li>
<li data-start="2490" data-end="2516">
<p data-start="2492" data-end="2516">RF-02 Registro de Médico</p>
</li>
<li data-start="2517" data-end="2542">
<p data-start="2519" data-end="2542">RF-03 Autenticación JWT</p>
</li>
<li data-start="2543" data-end="2576">
<p data-start="2545" data-end="2576">RF-04 Gestión de Disponibilidad</p>
</li>
<li data-start="2577" data-end="2605">
<p data-start="2579" data-end="2605">RF-05 Agendamiento de Cita</p>
</li>
<li data-start="2606" data-end="2633">
<p data-start="2608" data-end="2633">RF-06 Cancelación de Cita</p>
</li>
<li data-start="2634" data-end="2656">
<p data-start="2636" data-end="2656">RF-07 Reprogramación</p>
</li>
<li data-start="2657" data-end="2688">
<p data-start="2659" data-end="2688">RF-08 Notificación Automática</p>
</li>
<li data-start="2689" data-end="2718">
<p data-start="2691" data-end="2718">RF-09 Consulta de Historial</p>
</li>
<li data-start="2719" data-end="2751">
<p data-start="2721" data-end="2751">RF-10 Dashboard Administrativo</p>
</li>
</ul>
<hr data-start="2753" data-end="2756">
<h2 data-start="2758" data-end="2792">🔒 9. Requisitos No Funcionales</h2>
<h3 data-start="2794" data-end="2807">Seguridad</h3>
<ul data-start="2808" data-end="2933">
<li data-start="2808" data-end="2848">
<p data-start="2810" data-end="2848">Encriptación de contraseñas con bcrypt</p>
</li>
<li data-start="2849" data-end="2869">
<p data-start="2851" data-end="2869">JWT con expiración</p>
</li>
<li data-start="2870" data-end="2899">
<p data-start="2872" data-end="2899">Control de acceso por roles</p>
</li>
<li data-start="2900" data-end="2933">
<p data-start="2902" data-end="2933">Protección contra inyección SQL</p>
</li>
</ul>
<h3 data-start="2935" data-end="2950">Rendimiento</h3>
<ul data-start="2951" data-end="3036">
<li data-start="2951" data-end="2995">
<p data-start="2953" data-end="2995">Soporte mínimo de 50 usuarios concurrentes</p>
</li>
<li data-start="2996" data-end="3036">
<p data-start="2998" data-end="3036">Tiempo de respuesta menor a 3 segundos</p>
</li>
</ul>
<h3 data-start="3038" data-end="3056">Disponibilidad</h3>
<ul data-start="3057" data-end="3079">
<li data-start="3057" data-end="3079">
<p data-start="3059" data-end="3079">95% en entorno local</p>
</li>
</ul>
<h3 data-start="3081" data-end="3101">Confidencialidad</h3>
<ul data-start="3102" data-end="3160">
<li data-start="3102" data-end="3131">
<p data-start="3104" data-end="3131">Protección de datos médicos</p>
</li>
<li data-start="3132" data-end="3160">
<p data-start="3134" data-end="3160">Acceso restringido por rol</p>
</li>
</ul>
<hr data-start="3162" data-end="3165">
<h2 data-start="3167" data-end="3199">🌿 10. Metodología de Trabajo</h2>
<ul data-start="3201" data-end="3322">
<li data-start="3201" data-end="3220">
<p data-start="3203" data-end="3220">Metodología Scrum</p>
</li>
<li data-start="3221" data-end="3250">
<p data-start="3223" data-end="3250">Uso obligatorio de Git Flow</p>
</li>
<li data-start="3251" data-end="3273">
<p data-start="3253" data-end="3273">Estimación Fibonacci</p>
</li>
<li data-start="3274" data-end="3322">
<p data-start="3276" data-end="3322">Pull Requests obligatorios para merge a <code data-start="3316" data-end="3322">main</code></p>
</li>
</ul>
<hr data-start="3324" data-end="3327">
<h2 data-start="3329" data-end="3358">🌱 11. Estructura de Ramas</h2>
<pre class="overflow-visible! px-0!" data-start="3360" data-end="3497"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>main        → Producción</span><br><span>develop     → Desarrollo principal</span><br><span>release     → Versiones estables</span><br><span>feature/*   → Nuevas funcionalidades</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3499" data-end="3502">
<h2 data-start="3504" data-end="3537">📂 12. Estructura del Proyecto</h2>
<pre class="overflow-visible! px-0!" data-start="3539" data-end="3617"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border corner-superellipse/1.1 border-token-border-light bg-token-bg-elevated-secondary rounded-3xl"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="pointer-events-none absolute inset-x-px top-6 bottom-6"><div class="sticky z-1!"><div class="bg-token-bg-elevated-secondary sticky"></div></div></div><div class="corner-superellipse/1.1 rounded-3xl bg-token-bg-elevated-secondary"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>SIGCMI/</span><br><span>│</span><br><span>├── frontend/</span><br><span>├── backend/</span><br><span>├── database/</span><br><span>├── docs/</span><br><span>└── wiki/</span></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3619" data-end="3622">
<h2 data-start="3624" data-end="3652">🎓 13. Contexto Académico</h2>
<p data-start="3654" data-end="3705">Proyecto desarrollado para el programa ADSO – SENA.</p>
<p data-start="3707" data-end="3715">Incluye:</p>
<ul data-start="3717" data-end="3840">
<li data-start="3717" data-end="3743">
<p data-start="3719" data-end="3743">Arquitectura documentada</p>
</li>
<li data-start="3744" data-end="3769">
<p data-start="3746" data-end="3769">Diagramas UML completos</p>
</li>
<li data-start="3770" data-end="3800">
<p data-start="3772" data-end="3800">Modelo de datos implementado</p>
</li>
<li data-start="3801" data-end="3821">
<p data-start="3803" data-end="3821">Seguridad aplicada</p>
</li>
<li data-start="3822" data-end="3840">
<p data-start="3824" data-end="3840">Metodología ágil</p></li></ul><!--EndFragment-->
</body>
</html>