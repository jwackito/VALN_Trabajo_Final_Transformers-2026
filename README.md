# Trabajo Final — Modelos de Lenguaje Generativos

Entrenamiento de un transformer decoder-only sobre *The Lord of the Rings*.

El enunciado y el esqueleto de código están en
[`entrega_transformers_enunciado.ipynb`](entrega_transformers_enunciado.ipynb).

## Enunciado

Entrenar un modelo de lenguajes para que genere texto como en *The Lord of the Rings*
de J. R. R. Tolkien.

El dataset está disponible en
[The Lord of the Rings - Archive.org](https://archive.org/download/tolkien-j.-the-lord-of-the-rings-harper-collins-ebooks-2010/Tolkien-J.-The-lord-of-the-rings-HarperCollins-ebooks-2010_djvu.txt).
Se puede descargar usando `requests`.

## Preprocesamiento del dataset

Para que el trabajo refleje el esfuerzo individual de cada alumno, todas las apariciones
de uno de los personajes del libro deben ser reemplazadas por el nombre completo del
alumno. Se puede elegir cualquiera de estos personajes:

- Gandalf
- Galadriel
- Arwen
- Aragorn
- Sauron
- Saruman
- Gollum

Por ejemplo, si se elige `Gandalf`, todas las apariciones del string `Gandalf` deben ser
reemplazadas por el nombre y apellido del alumno:

```
'Gandalf' --> 'Joaquin Bogado'
```

## El tokenizer

Implementar un tokenizador usando el algoritmo BPE y expresiones regulares, con un
alfabeto de al menos 1260 símbolos (256 bytes + 1000 iteraciones + 4 tokens especiales).

- El nombre del alumno debe ser un token.
- `hobbit` debe ser un token.
- `ring` debe ser un token.
- `<EOT>` debe ser un token.

El notebook debe tener estas secciones bien separadas:

1. La carga del dataset.
2. La definición de la clase tokenizer.
3. El entrenamiento.
4. La verificación.

## El modelo de lenguajes

Definir un modelo de lenguajes que utilice transformers como los vistos en clase,
entrenarlo y hacer que genere 10000 tokens a partir del contexto vacío. El notebook debe
constar de:

1. Definición de los hiperparámetros del modelo y los parámetros de entrenamiento.
2. Definición de las capas del modelo (`SelfAttentionHead`, `MultiHeadAttention`,
   `TransformerBlock`).
3. Definición del modelo: una clase `LOTR_Generator` que implemente
   `generate(contexto, num_tokens)`.
4. Instanciación de un `LOTR_Generator` y un optimizador (`AdamW`).
5. El bucle de entrenamiento.
6. Los gráficos de diagnóstico.
7. Una celda que invoque a `generate()` para mostrar el resultado del modelo entrenado.

Los hiperparámetros del modelo están fijos para todos los grupos; los parámetros del
entrenamiento deben determinarse usando los gráficos de diagnóstico:

- Training/Validation loss
- Saturación de neuronas
- Desvanecimiento de los gradientes

## Entrega

Cada alumno sube su notebook a su propia carpeta dentro de `entregas/` mediante un
**fork** y una **rama feature**. No se aceptan pushes directos al repositorio original.

### 1. Hacer un fork

En GitHub, hacer clic en **Fork** (arriba a la derecha). Queda una copia en:

```
https://github.com/<tu-usuario>/VALN_Trabajo_Final_Transformers-2026
```

### 2. Clonar el fork

```bash
git clone https://github.com/<tu-usuario>/VALN_Trabajo_Final_Transformers-2026.git
cd VALN_Trabajo_Final_Transformers-2026
```

### 3. Crear la rama feature

```bash
git checkout -b entrega/APELLIDO__Nombre
```

### 4. Copiar la entrega a tu carpeta

La carpeta ya existe en `entregas/` y su nombre debe coincidir exactamente con
`APELLIDO1_APELLIDO2__Nombre1_Nombre2`:

```bash
cp entrega_transformers_enunciado.ipynb entregas/APELLIDO__Nombre/entrega_transformers.ipynb
```

Se puede borrar el archivo `.gitkeep` de la carpeta.

### 5. Commit y push

```bash
git add entregas/APELLIDO__Nombre
git commit -m "Entrega APELLIDO__Nombre"
git push origin entrega/APELLIDO__Nombre
```

### 6. Abrir el Pull Request

Desde GitHub, abrir un Pull Request desde `entrega/APELLIDO__Nombre` (en el fork) hacia
`main` del repositorio original.

### Reglas

- Un Pull Request por alumno.
- No modificar carpetas de otros alumnos ni archivos del repositorio base.
- No subir el dataset descargado ni checkpoints del modelo (el notebook los descarga solo).
- El notebook debe ejecutarse de punta a punta sin errores.
