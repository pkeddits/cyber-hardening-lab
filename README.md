# 🛡️ Cyber Hardening Lab

> Auditoria de segurança e hardening completo de servidor Linux — documentado com evidências antes e depois.

## 📌 Objetivo

Demonstrar capacidade de auditar, identificar vulnerabilidades e aplicar hardening em um servidor Linux, seguindo referências como CIS Benchmarks — com evidências documentadas de cada melhoria.

## 🛠️ Stack

- Ubuntu Server 22.04 LTS
- Lynis (auditoria de segurança)
- Nmap (scan de portas)
- Fail2Ban
- Auditd (log de comandos root)
- UFW (firewall)

## 🔍 Metodologia

```
1. Estado inicial
   └── Scan Nmap (portas abertas)
   └── Auditoria Lynis (score inicial)

2. Hardening aplicado
   └── Desabilitar serviços desnecessários
   └── Fechar portas expostas
   └── Configurar Fail2Ban
   └── Mudar porta SSH padrão
   └── Desabilitar login root direto
   └── Configurar Auditd

3. Estado final
   └── Scan Nmap (comparação)
   └── Auditoria Lynis (score final)
   └── Relatório de melhorias
```

## 📊 Resultados

| Métrica | Antes | Depois |
|---|---|---|
| Score Lynis | _Em breve_ | _Em breve_ |
| Portas abertas (Nmap) | _Em breve_ | _Em breve_ |
| Serviços ativos | _Em breve_ | _Em breve_ |

## ⚙️ O que foi aplicado

- [ ] Scan inicial com Nmap
- [ ] Auditoria inicial com Lynis
- [ ] Desabilitar serviços desnecessários
- [ ] Fechar portas expostas indevidamente
- [ ] Configurar Fail2Ban (proteção SSH)
- [ ] Trocar porta padrão do SSH
- [ ] Desabilitar login root via SSH
- [ ] Configurar Auditd para log de comandos root
- [ ] Scan final com Nmap (comparação)
- [ ] Auditoria final com Lynis (comparação de score)

## 📋 Checklist de Hardening

> Checklist reutilizável disponível em `checklist-hardening.md`

## 📸 Screenshots

> _Em breve_

## 📚 Aprendizados

> _Em breve_

## 🔗 Relacionado

- [linux-server-lab](https://github.com/pkeddits/linux-server-lab)
- [python-sysadmin-toolkit](https://github.com/pkeddits/python-sysadmin-toolkit)

---

> 📍 Parte do roadmap de estudos em Cloud · Cybersecurity · Infraestrutura — 2026
