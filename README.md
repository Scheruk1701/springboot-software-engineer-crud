# Spring Boot Software Engineer CRUD API

This project is a simple REST API built using Spring Boot and PostgreSQL that performs CRUD operations on a Software Engineer table.

## Features

* Create a software engineer
* Retrieve all engineers
* Retrieve engineer by id
* Update engineer
* Delete engineer

## Tech Stack

* Java
* Spring Boot
* Spring Data JPA
* PostgreSQL
* Maven

## API Endpoints

### Get all engineers

GET /api/v1/software-engineers

Example response:
[
{
"id": 1,
"name": "Orys",
"techStack": ".Net,Swift,C"
},
{
"id": 2,
"name": "Rogar",
"techStack": "Ruby on rails,Swift,C++"
}
]

---

### Get engineer by id

GET /api/v1/software-engineers/{id}

---

### Create engineer

POST /api/v1/software-engineers

Example body:
{
"name": "Lyonel",
"techStack": "Java, Spring Boot"
}

---

### Update engineer

PUT /api/v1/software-engineers/{id}

---

### Delete engineer

DELETE /api/v1/software-engineers/{id}

## Purpose

This project demonstrates a basic backend CRUD application using Spring Boot REST APIs.
