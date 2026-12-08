He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E030


## Entrada 1
- **Herramienta:ChatGPT**
- **Prompt (literal, copiado tal cual):Consulta sobre dudas de concurrencia, transacciones, bloqueos y comportamiento de Oracle durante la realización del Lab 8. **
```text

```
- **Código recibido (el fragmento, o la ruta del archivo donde está): No aplica. En este uso se empleó ChatGPT como tutor para comprender los conceptos y los resultados.**
```sql

```
- **Dónde lo usé (parte, script o pregunta):Durante la realización de los casos prácticos del Lab 8.**
- **Propósito (para qué lo necesitaba):Comprender los conceptos del laboratorio, interpretar los resultados de las pruebas y entender los errores que aparecían en Oracle.**
- **Qué hace: ChatGPT proporcionó explicaciones sobre el funcionamiento de las transacciones, la concurrencia y los bloqueos, y ayudó a interpretar los resultados. Las pruebas se realizaron en el entorno Oracle del laboratorio.**
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):No aplica**


##Entrada 2

**Herramienta: ChatGPT.**

**Prompt: Consulta sobre cómo solucionar los problemas de concurrencia detectados en los incidentes INC-806 e INC-808 del Lab 8. (Texto reconstruido; no es una transcripción literal).**

Código recibido:

INC-806:

SELECT saldo
INTO v_saldo
FROM u8.cuenta
WHERE id_cuenta = p_cuenta
FOR UPDATE;

INC-808:

CREATE OR REPLACE VIEW u8.v_campana AS
SELECT c.id_cliente, c.nombre
FROM u8.cliente c
WHERE c.segmento IS NOT NULL
AND NOT EXISTS (
    SELECT 1
    FROM u8.segmento_vetado v
    WHERE v.segmento = c.segmento
);

**Dónde lo usé: En las correcciones de los incidentes INC-806 e INC-808 del Lab 8.**

**Propósito: Corregir los problemas detectados y comprobar que las soluciones funcionaban en Oracle.**

**Qué hace: En INC-806, SELECT ... FOR UPDATE bloquea la fila de la cuenta seleccionada para evitar que otras transacciones la modifiquen simultáneamente mientras se realiza la operación. En INC-808, la vista utiliza NOT EXISTS para excluir los clientes cuyo segmento aparece en la tabla de segmentos vetados. Además, comprueba que el segmento del cliente no sea nulo.**

Evidencia de ejecución:

docs/bitacora/lab8/evidencia/incidentes/20261208T101205Z_INC-806_verificar.txt

docs/bitacora/lab8/evidencia/incidentes/20261208T101206Z_INC-808_verificar.txt
