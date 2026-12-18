# Laboratório Virtual FTTH — resultados medidos

Ambiente virtualizado do Safe Core SOC Lab para validar detecção de
anomalias e ataques DDoS na borda de redes FTTH de provedores regionais,
parte do projeto de mestrado de José Rodrigues dos Santos Neto
(PPgEEC/UFRN, Telecomunicações).

## Topologia

- MikroTik CHR RouterOS 7.20.7 virtualizado (identidade BORDA-FTTH-LAB)
- Assinante virtual atrás da borda, telemetria NetFlow v9 pré-CGNAT
  para coletor local
- Gerência restrita ao ambiente local; nenhum tráfego de teste sai do
  laboratório

## Baseline benigno (18/12/2026)

- 100 fluxos do assinante pré-NAT (50 uplink + 50 downlink),
  399 pacotes, 31.233 bytes
- Respostas conferidas: ICMP 36/36, UDP 39/39, DNS 20/20, TCP 19/19
- 300 janelas de features (1 s, 5 s e 10 s) e 100 eventos no formato
  do painel SOC

## Primeiro modelo (18/12/2026)

- Isolation Forest (300 árvores) treinado nas 100 janelas benignas de 5 s
- Limiar de alerta no percentil 95 do benigno: 0,5908

## Ataque controlado no laboratório (18/12/2026)

Rajadas isoladas a partir do assinante virtual (UDP, SYN e DNS),
capturadas via NetFlow: 29.210 fluxos do assinante.

| Cenário | Janelas de 5 s alertadas | Score médio |
|---|---|---|
| Rajada UDP | 25/25 | 0,6556 |
| Rajada SYN | 25/25 | 0,6263 |
| Rajada DNS | 25/25 | 0,6256 |

Primeiro alerta já na primeira janela completa de cada fase.

### Limite honesto

O controle benigno também alertou quase sempre neste primeiro teste:
o modelo detecta as rajadas, mas ainda não discrimina bem fora da
distribuição de treino. Baseline de 1 assinante e 100 janelas é
estreito. Próximos passos: baseline maior e multi-assinante,
calibração do limiar por taxa de falso positivo em validação temporal
e, só depois, mitigação com medição de MTTR.

## O que fica privado

Código-fonte do Safe Core, imagens da VM, capturas brutas e qualquer
credencial ou parâmetro ainda não publicado do framework. Esta página
traz apenas método e resultados já medidos, sem dados reais de
provedor ou assinante.
