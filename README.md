
# SojaData Pro (React + Leaflet + Recharts)

Projeto de análise agrícola com:
- Mapa com círculos coloridos por classificação (percentual da faixa min–max)
- Polígono do talhão com linha vermelha tracejada
- Alternância de camadas (Ruas / Satélite)
- Filtro de outliers (IQR)
- Gráficos por variável: Histograma, Boxplot e, para Produção, Dispersão

## Rodando
```bash
npm install
npm run dev
```

## CSV
- Colunas aceitas: `X,Y` (UTM 22S/23S) **ou** `lat,lng`, mais variáveis (`PROD,P,K,Ca,Mg`).
- Se usar UTM, escolha a zona no seletor do topo (Paraná: 22S ou 23S).
