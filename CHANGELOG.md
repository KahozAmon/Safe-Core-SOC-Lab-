# Histórico de mudanças — SAFE CORE SOC Lab (vitrine pública)

Formato inspirado em *Keep a Changelog*. Datas no fuso America/Fortaleza.

## 2026-12-18

### Publicado no site (safecoresec.com.br)
- Correções aplicadas e publicadas: rodapé com contato (Instagram, LinkedIn
  e portfólio), páginas de Política de privacidade e Termos de uso,
  linha do operador, título e descrição por página, "voltar ao início"
  no Laboratório, prévias públicas em Trilhas/Progresso/Conta, menu
  agrupado e melhorias de contraste. Rodapé validado em captura do
  mantenedor.

### Em andamento
- Laboratório virtual FTTH do framework de detecção e mitigação de DDoS
  na borda: MikroTik CHR (RouterOS) virtualizado como borda, assinante
  virtual e coletor NetFlow v9 com visibilidade pré-CGNAT. Baseline
  benigno, features por janela e ponte de eventos para o painel SOC em
  construção. O mesmo framework deve funcionar em equipamentos reais e
  em ambiente virtual, para quem pode montar a infraestrutura física e
  para quem não pode.
- Baseline benigno do laboratório virtual concluído: 101,5 s de tráfego
  de assinante (ICMP, DNS, UDP e TCP) atravessando a borda CHR, 100
  fluxos NetFlow v9 pré-CGNAT capturados (399 pacotes, 31.233 bytes),
  features em 300 janelas deslizantes de 1 s, 5 s e 10 s e 100 eventos
  reais no formato do painel SOC (score ainda nulo: modelo não
  treinado). Painel local do Safe Core lendo esses eventos.

## 2026-12-17

### Adicionado
- `LICENSE` MIT em nome de José Rodrigues dos Santos Neto; README passou a
  linkar e declarar a licença.

## 2026-12-12

### Adicionado
- Documentação pública de alto nível: `docs/ARQUITETURA.md` e
  `docs/CENARIOS-E-TRILHAS.md`.
- `CONTRIBUTING.md` com formas de contribuir e regras da casa.
- `SECURITY.md` com canal privado para reportar vulnerabilidades.
- Este `CHANGELOG.md`; README passou a linkar toda a documentação.

### Alterado
- README de vitrine completo: missão, público, cenários, trilhas, UNDERLAY,
  FTTH/ML, modo seguro, como começar, tecnologias e autor.
