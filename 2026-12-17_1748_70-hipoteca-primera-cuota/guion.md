# Vídeo 70 · Tu primera cuota de hipoteca: más de la mitad son intereses

Idea propia nueva i73 (finanzas puras; el anterior v69 fue mixto). Estilo v2, sin música, sin llamada a seguir.

## Narración
(ver guion.json; se genera con `build_spec.py voice`)

## Cifras (solo aritmética, ejemplo inventado y avisado)
Supuesto avisado en locución ("Imagina") y en pantalla (EJEMPLO): préstamo de 150.000 €, tipo fijo del 3 % anual, 25 años (300 cuotas mensuales iguales, sistema de amortización de cuota constante), sin comisiones, seguros ni cambios de tipo. No es un dato de mercado ni una recomendación.
- Tipo mensual r = 0,03/12 = 0,0025. Cuota = P·r / (1 − (1+r)^−300) = 711,32 € → "unos setecientos once euros".
- Primera cuota: intereses = 150.000 × 0,0025 = 375,00 € (52,7 % de la cuota → "más de la mitad"); capital = 711,32 − 375 = 336,32 € → "trescientos treinta y seis".
- A los 5 años (60 cuotas): pagado = 711,32 × 60 = 42.679,02 € → "más de cuarenta y dos mil"; capital amortizado = 21.741,79 € = 14,49 % de la deuda → "algo más de un catorce por ciento" (pantalla 14,5 %); intereses pagados en esos años = 20.937,23 €.
- Total a 25 años: 711,32 × 300 = 213.395,09 €; intereses = 63.395,09 € → "más de sesenta y tres mil" (42,3 % del préstamo).
- Todo comprobado por script (python, fórmula de anualidad y simulación mes a mes con el mismo resultado).
Sin fuentes externas, sin recomendaciones ni predicciones.
