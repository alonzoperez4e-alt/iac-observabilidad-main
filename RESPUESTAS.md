1.	¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?
Porque Prometheus está diseñado para series temporales, mientras que Loki procesa cadenas de texto plano o estructurado, que nos ayudan a entender porque falló algo leyendo el error exacto.
2.	¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?
Nos permite versionar la configuración en repositorios de GitHub y asegura que el stack se levante exactamente igual en cualquier máquina
3.	El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?
El host es la máquina completa, mientras que el contenedor está aislado y solo muestra lo que consume el proceso de la aplicación. Para alertar sobre una app debemos usar el del contenedor, porque un pico del sistema operativo podría disparar una falsa alarma.
4.	¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?
El intervalo es la frecuencia con la que Grafana ejecuta la consulta a Prometheus. El pending period indica cuánto tiempo seguido debe mantenerse la métrica superando el umbral para que la alarma pase de "Pendiente" a "Firing”.
