# Pieza 3 · Reel de entrevistas · Prompts para Claude chat / Cowork (Higgsfield)

## Ajustes para las 6 tomas (iguales en todas)
- Modelo: **Seedance 2.5**, modo `omni_reference`
- Duración: 4 s (toma 6: 5 s) · Formato: **9:16** · Audio: **activado**
- Borrador: **480p, draft activado** (después se finaliza solo lo aprobado)
- Referencia de personaje: el **job_id** indicado en cada toma (rol `image_references`)

## Estilo común (ya incluido en cada prompt)
Video vertical grabado con celular en mano, entrevista de calle en Quito, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película, sin letreros ni logos ni texto en pantalla, sonido ambiente real (tráfico, gente a lo lejos), acento ecuatoriano serrano (quiteño), tono relajado y natural.

---

## Toma 1 · Entrevistadora (gancho) · 0-2 s
Referencia: `f11b6cb0-934e-43e5-9a6a-6f929dbfbb18`

```
Video vertical grabado con celular en mano, entrevista de calle en el norte de Quito, luz natural fresca de día, ligero temblor de cámara, sin cámara lenta, sin look de película. La misma mujer de la imagen de referencia, con su micrófono negro liso, mira a cámara con una sonrisa natural y dice con acento quiteño, tono relajado: «A ver, ¿qué dicen de su WhatsApp del negocio?». Al fondo, gente caminando y tráfico desenfocado. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz clara, ambiente de calle de Quito.
```

## Toma 2 · Peluquera · 3-6 s
Referencia: `2a435f8c-1da9-45a2-816f-4420eb942e42`

```
Video vertical grabado con celular en mano, entrevista de calle en Quito frente a una peluquería de barrio, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película. La misma mujer de la imagen de referencia, con su delantal negro liso, mira su celular, lo baja y lo deja a un lado con gesto despreocupado; luego mira a cámara y dice con acento quiteño, tono relajado: «Ya le contesto después.». Un micrófono negro liso entra desde el borde del cuadro. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz natural, ambiente de calle de Quito.
```

## Toma 3 · Veterinario · 7-9 s
Referencia: `85b6f2b4-8f0d-4998-aba1-e9c5a8afff44`

```
Video vertical grabado con celular en mano, entrevista de calle en Quito frente a una clínica veterinaria, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película. El mismo hombre de la imagen de referencia, con su uniforme azul liso, levanta una libreta de tapa lisa hacia la cámara con cara de mucha confianza y dice con acento quiteño, tono relajado: «Lo tengo anotado en el cuaderno.». Un micrófono negro liso entra desde el borde del cuadro. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz natural, ambiente de calle de Quito.
```

## Toma 4 · Odontóloga · 10-13 s
Referencia: `00cdf8ae-524e-42c6-ad47-f2f6d2c3eada`

```
Video vertical grabado con celular en mano, entrevista de calle en Quito frente a la entrada de un consultorio, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película. La misma mujer de la imagen de referencia, con su bata blanca lisa y la mascarilla en el cuello, responde con seguridad y luego se ríe de forma espontánea. Dice con acento quiteño, tono relajado: «Lo atiendo en orden de llegada.». Un micrófono negro liso entra desde el borde del cuadro. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz natural y su risa, ambiente de calle de Quito.
```

## Toma 5 · Contadora · 14-16 s
Referencia: `45b89ca9-c97e-4529-a02c-82b3b6492a36`

```
Video vertical grabado con celular en mano, entrevista de calle en Quito frente a una oficina, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película. La misma mujer de la imagen de referencia revisa su celular, se da cuenta de algo, abre los ojos con sorpresa divertida y se ríe. Dice con acento quiteño, tono relajado: «Seguro ya me escribió… ayer.». Un micrófono negro liso entra desde el borde del cuadro. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz natural y su risa, ambiente de calle de Quito.
```

## Toma 6 · Entrevistadora (cierre) · 17-20 s (usa 5 s)
Referencia: `f11b6cb0-934e-43e5-9a6a-6f929dbfbb18`

```
Video vertical grabado con celular en mano, entrevista de calle en el norte de Quito, luz natural fresca de día, ligero temblor, sin cámara lenta, sin look de película. La misma mujer de la imagen de referencia, con su micrófono negro liso, mira a cámara con una sonrisa cálida y dice con acento quiteño, tono relajado y cercano: «Si te viste identificado, no estás solo. Estamos construyendo algo para esto. Sígueme.». Al terminar señala hacia la cámara con una sonrisa. Al fondo, gente y tráfico desenfocados. Sin letreros, sin logos, sin texto en pantalla. Audio: su voz clara, ambiente de calle de Quito.
```

> Nota: el cierre usa «identificado» tal como está en el guion del deck. Si prefieres femenino, cambia a «identificada, no estás sola».

---

## Después de generar
1. Revisar acento, manos/rostros y que el diálogo salga exacto; repetir tomas sueltas si hace falta.
2. Finalizar solo los borradores aprobados (1080p).
3. Montaje en vertical ≤ 20 s con cortes rápidos. En edición (no en la generación): rótulos de cada persona, texto «Cosas que se dicen sobre el WhatsApp del negocio:», «Estamos construyendo algo para esto · Sígueme», logo Iguana y @iguana.ec.
