# ⚽ Club Manager - Football Management Game

Um jogo de gerenciador de futebol completo, desenvolvido em HTML5, CSS3 e JavaScript vanilla, funcionando 100% no navegador sem dependências externas.

## 🎮 Características

### Gerenciamento de Clubes
- 🏆 **27 clubes reais** das principais ligas europeias:
  - Premier League (6 clubes)
  - La Liga (4 clubes)
  - Serie A (4 clubes)
  - Bundesliga (3 clubes)
  - Ligue 1 (3 clubes)
  - Liga Portugal (3 clubes)
  - Eredivisie (3 clubes)

### Elenco de Jogadores
- 📊 **Centenas de jogadores reais** com atributos coerentes
- 🎯 **8 habilidades especiais** que afetam o gameplay:
  - Driblador
  - Finalizador
  - Maestro do Passe
  - Parede Defensiva
  - E mais...
- 👤 Atributos completos: Velocidade, Drible, Chute, Passe, Defesa, Físico, Potencial, Visão de Jogo

### Sistema de Simulação
- ⚽ **Motor de simulação inteligente** considerando:
  - Força do ataque e defesa
  - Qualidade do meio-campo
  - Desempenho do goleiro
  - Desgaste físico e moral
  - Lesões de jogadores
- 🔄 **Substituições automáticas** quando jogadores se machucam
- 📈 Zebras realistas (times fracos podem ganhar ocasionalmente)

### Competições
- 🏅 **Liga Doméstica** completa com 38 rodadas
- 👑 **Champions League** com:
  - Fase de grupos
  - Mata-mata (oitavas, quartas, semis, final)
  - Simulação realista
- 🔴 **Rebaixamento** automático para times da parte inferior

### Mercado de Transferências
- 💰 **Mercado dinâmico** com oferta e procura realista
- 🤖 **IA compra e vende jogadores** automaticamente
- 📊 Estatísticas de mercado em tempo real
- 🎯 Sistema de negociação

### Progressão do Jogo
- ⏰ **Sistema de semanas** que avança com simulações
- 📅 **Calendário completo** de 38 rodadas + Champions League
- 📈 **Evolução de jogadores** com aumento de atributos
- 🎂 **Aposentadoria** natural de jogadores
- 🌟 **Descoberta de talentos** (wonderkids) ao longo da temporada
- 📊 **Artilharia** e estatísticas individuais de jogadores

### Interface
- 🎨 **Tema escuro profissional** com gradientes modernos
- ✨ **Animações suaves** e fluidas
- 📱 **Design responsivo** (desktop, tablet, mobile)
- 🎯 **7 abas principais**:
  - Dashboard
  - Elenco
  - Calendário
  - Liga
  - Mercado de Transferências
  - Champions League
  - Configurações

## 🚀 Como Jogar

1. Abra `index.html` no navegador
2. Escolha seu clube entre 27 opções reais
3. Gerencie seu elenco, negocie transferências
4. Simule partidas e compita pela Champions League
5. Ganhe títulos e construa uma dinastia

## 📁 Estrutura do Projeto

```
Club-Manager/
├── index.html                    # Interface principal
├── css/
│   ├── main.css                 # Estilos globais e tema
│   └── ui.css                   # Estilos específicos de componentes
├── js/
│   ├── data/
│   │   ├── clubs.js             # Database de 27 clubes reais
│   │   └── players.js           # Database de centenas de jogadores
│   ├── models/
│   │   ├── Player.js            # Modelo de jogador
│   │   ├── Club.js              # Modelo de clube
│   │   ├── Match.js             # Modelo de partida
│   │   ├── Season.js            # Gerenciador de temporada
│   │   ├── League.js            # Tabela da liga
│   │   └── ChampionsLeague.js   # Competição europeia
│   ├── engine/
│   │   ├── SimulationEngine.js  # Motor de simulação de partidas
│   │   └── TransferEngine.js    # Sistema de transferências
│   ├── ui/
│   │   ├── UIManager.js         # Gerenciador de interface
│   │   └── ModalManager.js      # Sistema de modais
│   ├── GameManager.js           # Controlador principal do jogo
│   └── main.js                  # Inicialização
├── .gitignore
└── README.md
```

## 🛠️ Tecnologias

- **HTML5** - Estrutura
- **CSS3** - Estilos (Grid, Flexbox, Animações)
- **JavaScript Vanilla** - Lógica do jogo (sem frameworks)
- **LocalStorage** - Persistência de dados

## 💾 Salvamento

Seu progresso é salvo automaticamente no LocalStorage do navegador. Você pode:
- Carregar um jogo salvo anterior
- Começar uma nova partida
- Limpar dados (reset completo)

## 🎯 Roadmap Futuro

- [ ] Sistema de treinamento de jogadores
- [ ] Customização de táticas e formação
- [ ] Modo multiplayer local
- [ ] Exportar/importar saves
- [ ] Estatísticas avançadas
- [ ] Sistema de injuries mais realista
- [ ] Modo carreira de 20+ anos
- [ ] Customização de clubes

## 📝 Licença

MIT - Livre para usar, modificar e distribuir

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se livre para:
- Reportar bugs
- Sugerir melhorias
- Fazer pull requests
- Adicionar novos jogadores/clubes

---

**Desenvolvido com ❤️ para amantes de futebol e programação**
