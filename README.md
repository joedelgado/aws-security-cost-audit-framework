🌐 **Language / Idioma:** [English](#english) | [Español](#español)

---

<a name="english"></a>
# 🛡️ AWS Security & Cost Optimization Audit Framework

A structured, **100% read-only** diagnostic framework designed to identify critical security misconfigurations and hidden billing leaks across small-to-medium AWS environments within a **5-business-day sprint**.

## 📋 Audit Scope & Methodology

### 1. Identity, Access & Encryption (`IAM` & `KMS`)
- [ ] **Root Account Hardening:** Verify MFA enforcement and zero active root access keys.
- [ ] **Least-Privilege IAM Audit:** Detect wildcard permissions (`*:*`, `s3:*`) in custom policies and service roles.
- [ ] **Credential Hygiene:** Identify inactive IAM users, unrotated access keys (>90 days), and unused roles.
- [ ] **Encryption at Rest & Transit:** Validate KMS Customer Managed Keys (CMK) usage and automatic key rotation.

### 2. Storage & Network Isolation (`S3`, `VPC`, `CloudFront`)
- [ ] **S3 Public Exposure Check:** Audit Block Public Access settings, bucket policies, and ACLs.
- [ ] **VPC & Security Groups:** Flag overly permissive ingress rules (`0.0.0.0/0` on SSH/RDP/DB ports) and unmonitored VPC Flow Logs.
- [ ] **Edge & API Security:** Review TLS/HTTPS enforcement on CloudFront distributions and authentication on API Gateway endpoints.

### 3. FinOps & Cost Leak Detection (`EC2`, `Lambda`, `DynamoDB`)
- [ ] **Orphaned Storage & IPs:** Locate unattached EBS volumes, obsolete EBS snapshots, and unassociated Elastic IPs.
- [ ] **Idle Compute & Dev Environments:** Identify oversized EC2 instances and non-production resources running 24/7.
- [ ] **Serverless & Database Efficiency:** Check Lambda timeout/memory over-provisioning and DynamoDB capacity modes (On-Demand vs. Provisioned).

## 📦 Standard Audit Deliverables
1. **Executive Risk Scorecard:** Findings categorized by severity (*Critical, High, Medium, Low*).
2. **Cost Optimization Ledger:** Quantified monthly savings opportunities.
3. **Actionable Remediation Roadmap:** Step-by-step CLI/Console instructions for engineering teams.

---

<a name="español"></a>
# 🛡️ Marco de Auditoría de Seguridad y Optimización de Costos en AWS

Un marco de diagnóstico estructurado y **100% de solo lectura**, diseñado para detectar brechas críticas de seguridad y fugas ocultas de facturación en entornos AWS de startups y pymes dentro de un **sprint de 5 días hábiles**.

## 📋 Alcance y Metodología de Auditoría

### 1. Identidad, Accesos y Cifrado (`IAM` y `KMS`)
- [ ] **Endurecimiento de Cuenta Root:** Verificar la activación obligatoria de MFA y cero llaves de acceso activas en el usuario root.
- [ ] **Auditoría IAM de Mínimo Privilegio:** Detectar permisos comodín excesivos (`*:*`, `s3:*`) en políticas personalizadas y roles de servicio.
- [ ] **Higiene de Credenciales:** Identificar usuarios IAM inactivos, llaves sin rotar (>90 días) y roles en desuso.
- [ ] **Cifrado en Reposo y en Tránsito:** Validar el uso de llaves administradas por el cliente (CMK) en KMS y su rotación automática.

### 2. Almacenamiento y Aislamiento de Red (`S3`, `VPC`, `CloudFront`)
- [ ] **Revisión de Exposición Pública en S3:** Auditar la configuración de *Block Public Access*, políticas de buckets y ACLs.
- [ ] **VPC y Grupos de Seguridad:** Detectar reglas de entrada demasiado permisivas (`0.0.0.0/0` en puertos SSH, RDP o bases de datos) y habilitar *VPC Flow Logs*.
- [ ] **Seguridad Perimetral y APIs:** Revisar el uso estricto de HTTPS/TLS en distribuciones CloudFront y controles de autenticación en API Gateway.

### 3. FinOps y Detección de Fugas de Costo (`EC2`, `Lambda`, `DynamoDB`)
- [ ] **Almacenamiento e IPs Huérfanas:** Localizar volúmenes EBS desvinculados, snapshots obsoletos e IPs Elásticas sin asociar que generan cargos fijos.
- [ ] **Cómputo Ocioso y Entornos Dev:** Identificar instancias EC2 sobredimensionadas y recursos de desarrollo encendidos 24/7.
- [ ] **Eficiencia Serverless y Bases de Datos:** Revisar sobreaprovisionamiento de memoria/tiempo en funciones Lambda y modos de capacidad en DynamoDB (*On-Demand* vs. *Provisioned*).

## 📦 Entregables Estándar de la Auditoría
1. **Matriz Ejecutiva de Riesgos:** Hallazgos clasificados por nivel de criticidad (*Crítico, Alto, Medio, Bajo*).
2. **Reporte de Optimización de Costos:** Oportunidades cuantificadas de ahorro mensual en USD.
3. **Hoja de Ruta de Remediación Accionable:** Instrucciones paso a paso (CLI/Consola) listas para ejecutar por el equipo técnico.

---
*Maintained by / Mantenido por **Joel Delgado** — Founder at **Veruaxon S.A.S.***
