# Normalización de la tabla `Registro_Cursos`

## Análisis Inicial (0NF)

La tabla original tiene la siguiente estructura:

| ID_Registro | Curso              | Profesor       | Email_Profesor     | Estudiantes           | Emails_Estudiantes                         | Créditos | Facultad     |
|--------------|-------------------|----------------|--------------------|-----------------------|---------------------------------------------|-----------|--------------|
| 1            | Bases de Datos     | Ana Torres     | ana@uni.edu        | Luis, María, Jorge    | luis@uni.edu, maria@uni.edu, jorge@uni.edu  | 4         | Ingeniería   |
| 2            | Programación Web   | Carlos López   | carlos@uni.edu     | Pedro, Ana, Lucía     | pedro@uni.edu, ana@uni.edu, lucia@uni.edu   | 5         | Ingeniería   |

### Problemas detectados (0NF)
- **Valores múltiples en una misma celda:**  
  Los campos `Estudiantes` y `Emails_Estudiantes` contienen listas separadas por comas.  
- **Redundancia de datos:**  
  Los correos de profesores y estudiantes se repiten si enseñan o cursan varias asignaturas.  
- **Dependencias no claras:**  
  Los atributos de profesores dependen del profesor, no del curso directamente.  
- **Dificultad para actualizar y mantener:**  
  Si se cambia el correo de un estudiante o profesor, hay que actualizarlo en múltiples registros.

Por lo tanto, la tabla **no cumple con la Primera Forma Normal (1NF)**.

---

## Primera Forma Normal (1NF)

### Regla:
Una tabla está en 1NF si:
1. Todos los campos contienen **valores atómicos** (no repetidos ni listas).
2. Cada registro es único e identificable mediante una clave primaria.

### Transformación
Se separan los valores múltiples en registros individuales.  
Cada fila representa la **inscripción de un estudiante en un curso**.

| ID_Registro | Curso             | Profesor     | Email_Profesor | Estudiante | Email_Estudiante | Créditos | Facultad   |
|--------------|------------------|---------------|----------------|-------------|------------------|-----------|------------|
| 1            | Bases de Datos   | Ana Torres   | ana@uni.edu    | Luis        | luis@uni.edu     | 4         | Ingeniería |
| 2            | Bases de Datos   | Ana Torres   | ana@uni.edu    | María       | maria@uni.edu    | 4         | Ingeniería |
| 3            | Bases de Datos   | Ana Torres   | ana@uni.edu    | Jorge       | jorge@uni.edu    | 4         | Ingeniería |
| 4            | Programación Web | Carlos López | carlos@uni.edu | Pedro       | pedro@uni.edu    | 5         | Ingeniería |
| 5            | Programación Web | Carlos López | carlos@uni.edu | Ana         | ana@uni.edu      | 5         | Ingeniería |
| 6            | Programación Web | Carlos López | carlos@uni.edu | Lucía       | lucia@uni.edu    | 5         | Ingeniería |

Ahora cada campo es **atómico**, y se puede usar `ID_Registro` como **clave primaria**.

---

## Segunda Forma Normal (2NF)

### Regla:
Una tabla está en 2NF si:
1. Está en 1NF.
2. Todos los campos no clave dependen **completamente de la clave primaria** (no de una parte de ella, en caso de clave compuesta).

### Análisis:
En la tabla actual, los datos de **Profesor**, **Email_Profesor**, **Créditos** y **Facultad** dependen del **Curso**, no del estudiante.  
Esto genera **dependencias parciales**.

### Transformación:
Dividimos en tres tablas:

#### Tabla `Cursos`
| ID_Curso | Nombre_Curso      | Créditos | Facultad     | ID_Profesor |
|-----------|-------------------|-----------|--------------|--------------|
| 1         | Bases de Datos    | 4         | Ingeniería   | 1            |
| 2         | Programación Web  | 5         | Ingeniería   | 2            |

#### Tabla `Profesores`
| ID_Profesor | Nombre_Profesor | Email_Profesor   |
|--------------|-----------------|------------------|
| 1            | Ana Torres      | ana@uni.edu      |
| 2            | Carlos López    | carlos@uni.edu   |

#### Tabla `Inscripciones`
| ID_Inscripcion | ID_Curso | Nombre_Estudiante | Email_Estudiante |
|----------------|-----------|-------------------|------------------|
| 1              | 1         | Luis              | luis@uni.edu     |
| 2              | 1         | María             | maria@uni.edu    |
| 3              | 1         | Jorge             | jorge@uni.edu    |
| 4              | 2         | Pedro             | pedro@uni.edu    |
| 5              | 2         | Ana               | ana@uni.edu      |
| 6              | 2         | Lucía             | lucia@uni.edu    |

Ahora no hay dependencias parciales.

---

## Tercera Forma Normal (3NF)

### Regla:
Una tabla está en 3NF si:
1. Está en 2NF.
2. No existen **dependencias transitivas** (atributos no clave que dependen de otros no clave).

### Análisis:
En `Inscripciones`, los datos de los estudiantes (`Nombre_Estudiante`, `Email_Estudiante`) se repiten.  
Se deben separar a una tabla independiente.

### Transformación final:

#### Tabla `Profesores`
| ID_Profesor | Nombre_Profesor | Email_Profesor   |
|--------------|-----------------|------------------|
| 1            | Ana Torres      | ana@uni.edu      |
| 2            | Carlos López    | carlos@uni.edu   |

#### Tabla `Cursos`
| ID_Curso | Nombre_Curso      | Créditos | Facultad     | ID_Profesor |
|-----------|-------------------|-----------|--------------|--------------|
| 1         | Bases de Datos    | 4         | Ingeniería   | 1            |
| 2         | Programación Web  | 5         | Ingeniería   | 2            |

#### Tabla `Estudiantes`
| ID_Estudiante | Nombre_Estudiante | Email_Estudiante |
|----------------|-------------------|------------------|
| 1              | Luis              | luis@uni.edu     |
| 2              | María             | maria@uni.edu    |
| 3              | Jorge             | jorge@uni.edu    |
| 4              | Pedro             | pedro@uni.edu    |
| 5              | Ana               | ana@uni.edu      |
| 6              | Lucía             | lucia@uni.edu    |

#### Tabla `Inscripciones`
| ID_Inscripcion | ID_Curso | ID_Estudiante |
|----------------|-----------|---------------|
| 1              | 1         | 1             |
| 2              | 1         | 2             |
| 3              | 1         | 3             |
| 4              | 2         | 4             |
| 5              | 2         | 5             |
| 6              | 2         | 6             |

Ahora cada atributo depende **solo de su clave primaria**.  
No hay redundancia ni dependencias transitivas.

---

## Conclusión

| Etapa | Problema principal | Solución aplicada |
|--------|---------------------|-------------------|
| 0NF → 1NF | Valores múltiples y repetidos | Se descompusieron los registros en valores atómicos |
| 1NF → 2NF | Dependencias parciales (curso → profesor) | Se separaron tablas de cursos y profesores |
| 2NF → 3NF | Dependencias transitivas (curso → estudiante) | Se creó tabla de estudiantes independiente |

### Beneficios de la normalización:
- **Integridad de datos:** los cambios se hacen en un solo lugar.  
- **Evita redundancia:** no se repiten nombres ni correos.  
- **Facilita mantenimiento:** estructura más limpia y relaciones bien definidas.  
- **Base sólida para consultas SQL eficientes**.
