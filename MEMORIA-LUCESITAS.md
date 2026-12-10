# Memoria del Proyecto: Lucesitas (Gestor de Ventas y Pedidos)

**Ultima actualizacion:** Diciembre 2026
**Estado actual:** Aplicacion estable. Rediseño de interfaz completado (Tema blanco con acentos azul neón). 5 modulos funcionales. Compilacion de APK exitosa.

---

## 1. Descripcion y Funciones Actuales
Aplicacion para gestionar la venta de modulos de luces LED, calculo de costos, ganancias y control de clientes.
1. **Inicio (Dashboard):** Resumen rapido de ventas del dia, pedidos activos, ganancia total y diezmo pendiente.
2. **Ventas:** 
   - Carga automatica de componentes por defecto segun la cantidad de modulos (BMS 1, Interruptor 1, LED 6, Baterias 4, Cables 12, Pegamento 1, Teipe 1, Clavos 10).
   - Calculo automatico de Inversion, Ganancia, Margen (Ganancia - Inversion) y Diezmo (10% de la ganancia, redondeado hacia arriba a la decena).
   - Historial con botones para Editar y Eliminar ventas.
3. **Pedidos:** 
   - Registro de clientes (nombre y telefono) con estados (Sin confirmar, En espera, Confirmado, Entregado).
   - Filtros por texto y por estado.
   - Boton "Vender" que redirige a la venta con el nombre cargado y marca el pedido como "Entregado" al guardar.
4. **Componentes:** Catalogo de precios actualizables de insumos.
5. **Ajustes:** Estadisticas globales y Exportacion/Importacion de datos en JSON.

---

## 2. Arquitectura y Tecnologia
* **Frontend:** HTML5, CSS3, JS puro (Todo en un solo archivo `lucesitas/index.html`). Sin frameworks externos.
* **Almacenamiento:** 100% local en el dispositivo mediante `localStorage` (Variable: `lucesitas_data_v2`).
* **Repositorio GitHub:** `rafaelzf1989/lucesitas-app`
* **Compilacion:** GitHub Actions usando **Capacitor 6** + **Java 21** + **Gradle 8.10.2**.

---

## 3. 🚨 SOLUCIONES CRITICAS DE COMPILACION (El "Santo Grial" del proyecto)
Para que la Accion de GitHub compile sin errores (especialmente por conflictos de Java y Kotlin), el archivo `.github/workflows/lucesitas.yml` **DEBE** tener exactamente estos pasos:

1. **Capacitor 6:** Se debe instalar la version 6 explicitamente (`npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6`). La version 7 rompe la compilacion.
2. **Java 21:** Usar `distribution: 'temurin'` y `java-version: '21'`.
3. **Gradle Parcheado:** Usar `sed` para cambiar el wrapper de Gradle de la version 8.2.1 a la 8.10.2:
   `sed -i 's/gradle-8.2.1-all.zip/gradle-8.10.2-all.zip/' android/gradle/wrapper/gradle-wrapper.properties`
4. **Forzar Kotlin:** Para evitar el error `Duplicate class kotlin...`, inyectar esta regla en `android/build.gradle` justo antes de compilar:
   `echo "configurations.all { resolutionStrategy { force 'org.jetbrains.kotlin:kotlin-stdlib:1.8.22' force 'org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.8.22' force 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.8.22' } }" >> android/build.gradle`
5. **Comando de compilacion:** `cd android && chmod +x gradlew && ./gradlew assembleDebug`

---

## 4. Instrucciones para el Futuro (Termux y Actualizaciones)
* **Subir cambios:** Usar SIEMPRE el comando personalizado `subir` en Termux.
* **Limites del portapapeles:** Si se necesita pegar codigo muy largo (como el HTML), dividirlo en partes usando `>` para el primero y `>>` para los siguientes bloques, de lo contrario el teclado del telefono corta el texto.
* **Instalacion:** Al probar un APK nuevo, borrar cache y datos de la app anterior (o desinstalarla) para evitar que el localStorage antiguo cause conflictos visuales.

---

## 5. Tareas Pendientes / Futuro
1. *(Futuro)* Módulo de inventario automatico (descontar stock al vender). El usuario decidio dejarlo para una version posterior.
2. *(Futuro)* Filtrar el historial de ventas por fecha o mes en el modulo de Ventas.
3. *(Futuro)* Integracion con WhatsApp para enviar presupuestos a los clientes desde la lista de pedidos.
