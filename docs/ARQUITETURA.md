# Arquitetura — SAFE CORE SOC Lab

Visão de alto nível da plataforma. Este documento é público e deliberadamente
não contém segredos, credenciais, endereços internos nem detalhes que
comprometam a operação. O código-fonte é mantido em repositório privado;
este repositório é a vitrine pública do projeto.

## Propósito

Formar analistas de SOC com prática guiada e evidência: telemetria sintética,
investigação de incidentes simulados, engenharia de detecção, emulação segura
e reflexão pós-incidente — tudo em modo seguro e didático, sem qualquer ação
contra sistemas reais de terceiros.

## Componentes

| Camada | Papel |
|---|---|
| Interface web | Aplicação responsiva em TypeScript: cenários, trilhas, manual, recursos e progresso do aluno. |
| Servidor | API que autentica o aluno, serve os cenários e registra decisões e progresso. |
| Banco de dados | Contas, progresso nas trilhas e resultados das investigações. |
| Conteúdo | Cenários de investigação, trilhas de aprendizagem, UNDERLAY (Telecom + SOC) e FTTH/ML, versionados como conteúdo didático. |
| Autenticação | Acesso por e-mail, com confirmação e recuperação de conta. |

## Fluxo do aluno

1. Acessa o laboratório e cria a conta.
2. Escolhe um cenário de investigação ou segue uma trilha.
3. Analisa as evidências sintéticas, decide e registra o raciocínio.
4. Recebe a reflexão pós-incidente e acumula progresso documentado.

## Princípios

- **Seguro por desenho:** dados sintéticos e emulação controlada; nenhum
  exercício atinge sistemas reais.
- **Evidência acima de opinião:** cada decisão do aluno fica registrada e
  pode virar portfólio.
- **Acesso é parte da missão:** treino técnico gratuito e sério para quem
  enfrenta barreiras de custo, prática ou oportunidade.
- **Ponte campo–SOC:** a experiência de telecomunicações (FTTH, telemetria,
  borda de rede) alimenta os cenários de defesa.

## Frentes relacionadas

- **UNDERLAY — Da Torre ao Alerta:** framework TSC (Telecom + SOC), com
  artefatos e runbook de estudo.
- **FTTH / ML:** detecção inteligente de anomalias e ataques DDoS em redes
  FTTH de provedores regionais, com machine learning na borda e telemetria
  NetFlow — linha de pesquisa do fundador no PPgEEC/UFRN.

## Privacidade

O laboratório coleta apenas o necessário para autenticação e progresso de
aprendizagem. Detalhes na página de Privacidade do site:
https://www.safecoresec.com.br
