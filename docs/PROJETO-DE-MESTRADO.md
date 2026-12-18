# Projeto de Mestrado — Detecção e Mitigação Inteligente de Anomalias e Ataques DDoS em Redes FTTH

**Autor:** José Rodrigues dos Santos Neto
**Programa:** PPgEEC/UFRN — Mestrado Acadêmico, Área de Concentração
Telecomunicações, Linha Sistemas de Telecomunicações (ST), seleção 2027.1
**Título:** Detecção e Mitigação Inteligente de Anomalias e Ataques DDoS
em Redes FTTH de Provedores Regionais Utilizando Machine Learning na Borda

## O problema

Provedores regionais FTTH sofrem ataques DDoS sem visibilidade fina do
tráfego por assinante e sem ferramentas leves de detecção na borda.
Quando o ataque entra, a mitigação comum é grosseira (derrubar o bloco
inteiro) e pune assinantes legítimos junto.

## A proposta

Framework leve na borda da rede:

1. **Telemetria pré-CGNAT** — NetFlow v9 exportado pelo roteador de
   borda (MikroTik RouterOS), com visibilidade por assinante antes da
   tradução de endereços.
2. **Features por janela** — janelas deslizantes de 1 s, 5 s e 10 s com
   taxa de pacotes/bytes, entropia de portas e destinos, frações por
   protocolo e direção.
3. **Detecção por anomalia** — Isolation Forest (e Autoencoder como
   comparação) treinado no tráfego benigno, sem depender de assinaturas.
4. **Mitigação granular** — planos A/B/C (BGP Flowspec via speaker
   externo, firewall/address-list via API do RouterOS e contenção
   seletiva), validados experimentalmente antes de qualquer promessa.
5. **SOC** — eventos pontuados alimentam o painel do Safe Core SOC Lab.

Visão: o mesmo framework utilizável em equipamentos reais, para quem
tem infraestrutura, e em ambiente virtualizado, para quem não tem —
democratizando o acesso à detecção de DDoS na borda FTTH.

## Estado da seleção (dezembro de 2026)

- Inscrição homologada; desempenho acadêmico 8,8
- Memorial e projeto aprovados na Etapa 4 (nota 6,0)
- Resultado parcial e final conforme calendário oficial do PPgEEC

## Validação em laboratório virtual

Resultados medidos no laboratório virtual FTTH estão em
[LABORATORIO-VIRTUAL-FTTH.md](LABORATORIO-VIRTUAL-FTTH.md): baseline
benigno real via NetFlow, primeiro Isolation Forest treinado e ataque
controlado isolado detectado em 25/25 janelas de 5 s por cenário
(UDP, SYN e DNS), com o limite honesto de discriminação ainda em
calibração.

## O que não está aqui

Texto integral do projeto/memorial submetidos, dataset, limiares e
parâmetros ainda não publicados e código-fonte do Safe Core. Esta
página documenta problema, arquitetura e resultados já medidos.
