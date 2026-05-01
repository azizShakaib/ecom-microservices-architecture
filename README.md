# 🚀 E‑Commerce Microservices Platform

[![Java](https://img.shields.io/badge/Java-21-red)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.14-brightgreen)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.0.1-blue)](https://spring.io/projects/spring-cloud)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-3.2+-black)](https://kafka.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-24.0+-blue)](https://docker.com/)
[![Keycloak](https://img.shields.io/badge/Keycloak-26.6-purple)](https://www.keycloak.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## 📋 Overview

This project is a **production‑ready, event‑driven microservices ecosystem** built with Spring Boot 3.x and Spring Cloud. It implements the same patterns used by Netflix, Uber, and Alibaba – service discovery, API gateway, asynchronous messaging, distributed tracing, circuit breakers, and centralized OAuth2 security.

### 🎯 What You’ll Find Here

| Capability | Implementation |
|------------|----------------|
| **Service discovery & load balancing** | Netflix Eureka + `@LoadBalanced` WebClient |
| **API gateway** | Spring Cloud Gateway (WebFlux) with route rewriting |
| **Synchronous communication** | WebClient + Eureka (Order ↔ Inventory) |
| **Asynchronous (event‑driven)** | Apache Kafka (Order → Notification) |
| **Resilience** | Resilience4J circuit breaker, retries, timeouts |
| **Security** | Keycloak OAuth2 (client credentials grant) |
| **Distributed tracing** | Zipkin + Micrometer tracing |
| **Metrics & monitoring** | Prometheus + Grafana dashboards |
| **Containerisation** | Docker Compose (Kafka, Zookeeper, Keycloak, Zipkin, Prometheus, Grafana) |
| **Database per service** | MySQL (Order, Inventory) + MongoDB (Product) |

## 🧱 Architecture Diagram
