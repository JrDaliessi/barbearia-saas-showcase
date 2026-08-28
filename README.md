# BarberShop SaaS

> Estudo de caso público de uma plataforma de gestão para barbearias e salões. O código-fonte completo permanece privado.

## Visão geral

SaaS responsivo para organizar agenda, profissionais, clientes, serviços, comissões, pagamentos e indicadores de desempenho de estabelecimentos de beleza.

## Problema resolvido

Pequenos estabelecimentos perdem tempo com agendas informais, conflitos de horário e controle financeiro fragmentado. A solução reúne operação e visão gerencial em uma experiência simples para celular e desktop.

## Funcionalidades planejadas e implementadas

- agenda por profissional e serviço;
- cadastro de clientes e histórico de atendimento;
- catálogo de serviços, duração e preços;
- controle de equipe e comissões;
- dashboard com indicadores;
- autenticação e isolamento de dados;
- pagamentos e assinaturas;
- experiência PWA.

## Tecnologias

`Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `Supabase` · `Stripe` · `Radix UI` · `Recharts` · `PWA`

## Modelo de produto

A arquitetura é preparada para múltiplos estabelecimentos, com separação de dados por tenant e possibilidade de planos de assinatura.

```mermaid
flowchart TD
    CLIENTE[Cliente] --> AGENDA[Agenda]
    PROF[Profissional] --> AGENDA
    AGENDA --> GESTAO[Gestão do salão]
    GESTAO --> DASH[Indicadores]
```

## Segurança e privacidade

- autenticação com Supabase;
- regras de acesso por estabelecimento;
- segredos e dados reais fora do repositório público;
- integrações de pagamento executadas no servidor.

## Status

Produto em desenvolvimento. Este repositório apresenta a proposta, o escopo e as competências aplicadas sem publicar código proprietário ou informações de clientes.

## Autor

Desenvolvido por [Amauri Daliessi Junior](https://github.com/JrDaliessi).
