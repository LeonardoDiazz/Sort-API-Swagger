<div align="center">

# 🔢 Sort API · Swagger

**API REST que ordena números con Bubble, Insertion y Selection Sort, documentada con Swagger UI.**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger_UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

---

## ✨ ¿Qué hace?

Recibe una cadena de números separados por comas y devuelve el arreglo **ordenado con el algoritmo que elijas**. Los tres algoritmos están implementados a mano en `SortService`, sin usar `Arrays.sort`.

Este repositorio es la versión de la API con **Swagger UI integrado** (`springdoc-openapi`), para probar cada endpoint desde el navegador sin necesidad de Postman.

```mermaid
flowchart LR
    U["Navegador / cliente"] -- "POST { cadena: '5,2,9,1' }" --> C["SortController"]
    C -- "convierte a int[]" --> S["SortService<br/>Bubble · Insertion · Selection"]
    S -- "[1, 2, 5, 9]" --> U
```

---

## 🔌 Endpoints

Base: `http://localhost:8080/api/sort`

| Método | Ruta | Algoritmo |
|---|---|---|
| `POST` | `/burbuja` | Bubble Sort |
| `POST` | `/insertion` | Insertion Sort |
| `POST` | `/selection` | Selection Sort |

**Ejemplo**

```bash
curl -X POST http://localhost:8080/api/sort/burbuja \
  -H "Content-Type: application/json" \
  -d '{"cadena": "5,2,9,1,7"}'
```

```json
[1, 2, 5, 7, 9]
```

---

## 📖 Swagger UI

Con la aplicación en ejecución, abre:

- **Swagger UI:** <http://localhost:8080/swagger-ui/index.html>
- **OpenAPI (JSON):** <http://localhost:8080/v3/api-docs>

---

## 🚀 Cómo ejecutarlo

**Requisitos:** JDK 21 y Maven (o el wrapper incluido).

```bash
git clone https://github.com/LeonardoDiazz/Sort-API-Swagger.git
cd Sort-API-Swagger/Spring_Sort_API-master
./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
```

---

## 🗂️ Estructura

```text
Spring_Sort_API-master/src/main/java/com/example/demo/
├── controller/   SortController (endpoints REST)
├── service/      SortService (Bubble, Insertion y Selection Sort)
└── dto/          RequestCadena (cuerpo de la petición)
```

---

## 🧠 Lo que practiqué

- Creación de endpoints REST con **Spring Boot**.
- Implementación de algoritmos de ordenamiento sin librerías.
- Documentación automática de una API con **Swagger / OpenAPI**.

---

## 👤 Autor

**Leonardo Díaz Espinosa** · Estudiante de Desarrollo de Software Multiplataforma, UTEZ
[GitHub](https://github.com/LeonardoDiazz)
