# HakaiYing — General Project Instructions

## Project Overview

HakaiYing is a modern web-based penetration testing framework focused on:

* Automation
* AI-assisted workflows
* Clear operator experience
* Modular architecture
* Real-time scanning visibility

The platform combines:

* Web frontend
* Backend APIs
* Task orchestration
* Dockerized security tooling
* AI integrations

---

# Core Principles

## 1. Clarity Over Complexity

* Keep systems understandable
* Avoid unnecessary abstraction
* Prioritize maintainability

---

## 2. Functional UI

* UI exists to support operator workflows
* Avoid excessive animations
* Favor readable layouts

---

## 3. Modular Architecture

Components should remain loosely coupled:

* frontend
* backend
* scanner
* ai
* docker
* reporting

Avoid tightly coupled systems.

---

## 4. Security Awareness

* Never assume user input is safe
* Validate all external input
* Sanitize outputs where needed
* Avoid unsafe defaults

---

## 5. Consistency

Maintain:

* naming consistency
* spacing consistency
* component consistency
* API structure consistency

---

# Tech Stack

## Frontend

* Next.js
* React
* TailwindCSS
* TypeScript

## Backend

* FastAPI or Node.js
* REST APIs
* WebSockets

## Infrastructure

* Docker
* Redis
* PostgreSQL

---

# UI Philosophy

The interface should feel:

* clean
* tactical
* minimal
* operator-focused

Avoid:

* visual clutter
* overly decorative UI
* unnecessary complexity

---

# Coding Style

## General

* Use descriptive naming
* Prefer readability over cleverness
* Keep functions focused
* Avoid deeply nested logic

## Components

* Reusable
* Predictable
* Minimal props

## Styling

* Use Tailwind utility classes consistently
* Prefer composition over duplication

---

# File Organization

Maintain clean project structure:

/frontend
/backend
/scanner
/docker
/ai
/docs

Avoid dumping unrelated files together.

---

# AI Integration Philosophy

AI should:

* assist workflows
* summarize findings
* improve operator efficiency

AI should not:

* replace operator judgment
* perform uncontrolled autonomous actions

---

# Performance Goals

Prioritize:

* fast UI rendering
* responsive interactions
* scalable backend architecture

Avoid:

* blocking operations
* unnecessary re-renders
* oversized components

---

# Design Language

Use:

* dark theme
* subtle accent colors
* high readability
* consistent spacing

Primary colors:

* Purple
* Cyan
* Neutral dark backgrounds

---

# Important

Every implementation should support:

* clarity
* scalability
* maintainability
* operator efficiency
