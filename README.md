# 🎰 Cassino/Casa de Poker Real-Time Alert System - Sistema de Notificação Inteligente

> ⚠️ **Nota de Confidencialidade:** Este repositório contém a documentação técnica e a arquitetura do projeto. O código-fonte sensível e os dados dos clientes foram omitidos para conformidade com NDA e LGPD.

## 🎯 O Desafio
Um cassino local precisava preencher mesas de Poker rapidamente assim que elas abriam. O processo manual envolvia o gerente rolar a lista de contatos e mandar mensagens uma a uma, o que era lento e ineficiente.
Eles precisavam de um sistema para **notificar instantaneamente** apenas os jogadores relevantes, sem incomodar quem joga outras modalidades.

## 💡 A Solução
Desenvolvi um **Sistema de Alerta em Tempo Real** orquestrado via **n8n**. O workflow atua como uma ponte entre o Gerente do Cassino e os Jogadores.

O fluxo é simples e eficaz:
1.  **Gatilho:** O gerente envia um comando curto para um Bot privado no Telegram (ex: `abriu texas_500`).
2.  **Filtragem:** O sistema identifica o jogo e consulta no banco de dados quem tem essa preferência.
3.  **Disparo (Broadcasting):** Convites personalizados são enviados via WhatsApp para a lista filtrada, usando atrasos anti-spam.

## 🛠️ Stack Tecnológica

| Componente | Tecnologia | Função |
| :--- | :--- | :--- |
| **Interface de Gatilho** | Telegram Bot | Centro de comando do gerente para abrir mesas. |
| **Orquestração** | n8n (Self-hosted) | Lógica de fluxo, parser Regex e loops de envio. |
| **Banco de Dados** | Supabase (PostgreSQL) | Perfis de jogadores, preferências e logs de envio. |
| **Mensageria** | Evolution API (WhatsApp) | Gateway para envio dos convites. |

---

## 📐 Arquitetura do Sistema

O diagrama abaixo ilustra o fluxo orientado a eventos, desde o comando do gerente até o celular do jogador.

```mermaid
graph TD
    %% Definição de Estilos (Texto em Preto)
    classDef user fill:#f9f,stroke:#333,stroke-width:2px,color:#000;
    classDef logic fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#000;
    classDef db fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000;
    classDef action fill:#e1f5fe,stroke:#0277bd,stroke-width:2px,color:#000;

    Manager([👨‍💼 Gerente do Cassino]):::user -->|Mensagem: 'Texas 100 Aberta'| Telegram[Gatilho Bot Telegram]
    
    subgraph "Motor de Processamento (n8n)"
        Telegram -->|Webhook| Regex{⚙️ Parser Regex}:::logic
        Regex -->|Extrair: 'texas_100'| DB_Query
        
        DB_Query[🔍 RPC: Buscar Interessados]:::db <--> Supabase[(🗄️ Supabase PostgreSQL)]
        
        DB_Query -->|Lista de Players| Split[⚡ Divisão em Lotes]:::logic
        
        Split -->|Loop| Jitter[⏳ Delay Aleatório 5-20s]:::logic
        Jitter -->|Segurança Anti-Ban| Send[📲 Enviar WhatsApp]:::action
        Send -->|Log de Histórico| Supabase
    end

    Send --> Player([🃏 Dispositivo do Jogador]):::user
````

## 🚀 Engenharia e Funcionalidades Chave

### 1\. Regex Pattern Matching (Baixa Latência)

Em vez de usar LLMs pesados para comandos simples, implementei lógica eficiente de **Regex (Expressões Regulares)** em nós JavaScript para extrair o tipo de jogo e valores do texto bruto. Isso garante latência de milissegundos.

### 2\. Broadcasting Direcionado (RPC)

Para evitar a fadiga do usuário (spam), o sistema usa uma **Remote Procedure Call (RPC)** no PostgreSQL. Ela filtra os jogadores com base em tags de preferência (`preference_tags`). Um jogador de *Omaha* nunca recebe alerta de *Texas Hold'em*.

### 3\. Heurística Anti-Spam

Para proteger a reputação do número de envio, o workflow implementa um **Algoritmo de Jitter**. Ele introduz um atraso aleatório (entre 5 a 20 segundos) entre cada mensagem enviada no loop, simulando comportamento humano e evadindo filtros de spam automatizados.

### 4\. Auditoria e Logs

Cada convite enviado é registrado no Supabase com timestamp e conteúdo da mensagem, permitindo que o cassino rastreie taxas de conversão e efetividade das campanhas.

-----

*Desenvolvido por [Jeferson Junior](https://www.linkedin.com/in/jeferson-junior-as/)*
