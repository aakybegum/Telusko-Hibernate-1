# 🧩 HIBERNATE ORM + POSTGRESQL LEARNING PROJECT

This is a beginner-friendly Java project built to understand the fundamentals of Hibernate ORM and its integration with PostgreSQL.

The project demonstrates how Java objects are mapped to database tables and how data persistence works without using Spring Boot.

## 🚀 TECHNOLOGIES USED
Java
Hibernate ORM
Jakarta Persistence API (JPA)
PostgreSQL
Hibernate Configuration XML

## 🎯 PROJECT PURPOSE

The main goal of this project is to learn:

What ORM (Object Relational Mapping) is
How Hibernate works internally
How to configure Hibernate manually (without Spring Boot)
Session and Transaction lifecycle
How Java objects are saved into a relational database

## 🏗 PROJECT STRUCTURE
Student.java → Entity class mapped to database table
Main.java → Application entry point (session & transaction handling)
hibernate.cfg.xml → Hibernate configuration file

## ⚙️ HOW IT WORKS
A Student object is created in Java
Hibernate configuration is loaded
A SessionFactory is built
A session is opened
A transaction is started
The object is persisted into the database
Transaction is committed
Session and SessionFactory are closed

## 📌 NOTES
This project is for learning purposes
No Spring Boot is used intentionally to understand Hibernate core concepts
SQL queries are printed in the console for learning visibility

## 👩‍💻 AUTHOR

Built by Begüm Akyazıcı
Learning Java backend development & Hibernate ORM ☕
