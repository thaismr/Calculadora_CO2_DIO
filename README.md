# 🌿 EcoTrip - Calculadora de Pegada de Carbono

Uma aplicação web interativa para calcular a pegada de carbono de viagens entre cidades brasileiras, promovendo viagens mais sustentáveis e conscientes.

## 🎯 Sobre o Projeto

**EcoTrip** é uma calculadora que ajuda viajantes a entender o impacto ambiental de suas viagens. Com ela, você pode:

- Calcular a emissão de CO₂ baseada no meio de transporte escolhido
- Comparar o impacto ambiental de diferentes formas de transporte
- Saber quantas árvores seriam necessárias para compensar a emissão de CO₂
- Fazer escolhas mais sustentáveis para suas viagens

## ✨ Funcionalidades

- ✅ **Cálculo de Emissões**: Calcula kg de CO₂ emitidos em uma viagem
- ✅ **Múltiplos Meios de Transporte**: Avião, Carro a Gasolina, Carro Elétrico, Ônibus e Trem
- ✅ **Cidades Brasileiras**: 10 principais cidades para seleção de origem e destino
- ✅ **Compensação Ambiental**: Mostra quantas árvores são necessárias para compensar
- ✅ **Cálculo por Passageiro**: Emissão individualizada por viajante
- ✅ **Interface Responsiva**: Funciona em desktop, tablet e mobile
- ✅ **Acessibilidade**: Implementação de ARIA labels e semântica HTML

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Estilos responsivos com variáveis CSS
- **JavaScript Vanilla**: Lógica da aplicação sem dependências externas
- **Google Fonts**: Tipografia com Poppins e Roboto

## 📁 Estrutura do Projeto

```
Calculadora_CO2_DIO/
├── index.html             # Arquivo principal HTML
├── css/
│   └── style.css          # Estilos da aplicação
├── js/
│   ├── config.js          # Configurações e fatores de emissão
│   ├── routes-data.js     # Cidades e distâncias entre elas
│   ├── calculator.js      # Lógica de cálculo de emissões
│   ├── ui.js              # Manipulação do DOM e interface
│   └── app.js             # Inicialização e gerenciamento de eventos
├── img/
│   └── banner.png         # Imagem de background do header
└── README.md              # Este arquivo
```

## 🚀 Como Usar

1. **Abra a aplicação** no navegador (abra `index.html`)
2. **Selecione a cidade de origem** no primeiro dropdown
3. **Selecione a cidade de destino** no segundo dropdown
4. **Escolha o meio de transporte** desejado
5. **Informe o número de passageiros** (mínimo 1)
6. **Clique em "Calcular Pegada"** para ver os resultados

Os resultados mostram:

- 📍 Rota (origem → destino)
- 📏 Distância percorrida em km
- 🚗 Meio de transporte selecionado
- 👥 Número de passageiros
- 💨 Total de kg CO₂ emitidos
- 💨 Emissão por passageiro
- 🌱 Número de árvores necessárias para compensação

## 📊 Dados Utilizados

### Cidades Brasileiras Disponíveis

1. São Paulo (SP)
2. Rio de Janeiro (RJ)
3. Brasília (DF)
4. Salvador (BA)
5. Fortaleza (CE)
6. Belo Horizonte (MG)
7. Manaus (AM)
8. Recife (PE)
9. Curitiba (PR)
10. Porto Alegre (RS)

### Meios de Transporte e Fatores de Emissão

| Transporte       | Emissão (kg CO₂/km) |
| ---------------- | ------------------- |
| Avião            | 0.255               |
| Carro a Gasolina | 0.192               |
| Ônibus           | 0.089               |
| Trem             | 0.041               |
| Carro Elétrico   | 0.053               |

_\*Fatores baseados em estudos de impacto ambiental de transportes_

### Compensação Ambiental

- **6 árvores** são necessárias para compensar **1 tonelada (1000 kg) de CO₂** em um ano
- Baseado em: 1 árvore compensa aproximadamente 16.67 kg de CO₂/ano

## 💡 Como Funciona o Cálculo

### Fórmula de Emissão

```
Emissão Total (kg CO₂) = Distância (km) × Fator de Emissão × Número de Passageiros
```

### Exemplo

Viagem São Paulo → Rio de Janeiro de carro a gasolina com 4 passageiros:

- Distância: 430 km
- Fator de Emissão (carro gasolina): 0.192 kg CO₂/km
- Passageiros: 4
- **Emissão Total**: 430 × 0.192 × 4 = **329.92 kg CO₂**
- **Emissão por Passageiro**: 329.92 ÷ 4 = **82.48 kg CO₂**
- **Árvores Necessárias**: Math.ceil(329.92 ÷ 1000 × 6) = **2 árvores**

## 📝 Arquivos JavaScript Explicados

### `config.js`

Define constantes globais:

- Fatores de emissão para cada meio de transporte
- Configurações de compensação ambiental
- Métodos auxiliares para obter fatores de emissão

### `routes-data.js`

Contém dados estáticos:

- Array de cidades disponíveis
- Dicionário de distâncias entre cidades
- Métodos para obter distâncias e validar rotas

### `calculator.js`

Lógica pura de cálculo:

- `getDistance()`: Obtém distância entre duas cidades
- `calculateEmission()`: Calcula emissão de CO₂
- `calculateTreesNeeded()`: Calcula árvores para compensação
- `performFullCalculation()`: Agregador que realiza cálculo completo

### `ui.js`

Manipulação da interface:

- `initializeCache()`: Cacheia elementos do DOM
- `populateSelects()`: Popula os dropdowns com cidades
- `getFormData()`: Captura e valida dados do formulário
- `showResult()`: Exibe resultados na tela
- `showError()`: Exibe mensagens de erro
- `resetForm()`: Limpa o formulário

### `app.js`

Inicialização e orquestração:

- Aguarda carregamento do DOM
- Configura listeners de eventos
- Gerencia o fluxo do cálculo
- Conecta todos os módulos

## 🎨 Design e Acessibilidade

- **Paleta de Cores**: Verde floresta, azul céu e branco (tema eco-friendly)
- **Tipografia**: Poppins (títulos) e Roboto (corpo)
- **Gradientes**: Backgrounds com gradientes suaves
- **Responsividade**: Mobile-first approach
- **ARIA Labels**: Suporte a leitores de tela
- **Modo Escuro**: Suporte automático a preferências do sistema

## 🔧 Instalação

Nenhuma instalação necessária! A aplicação é 100% client-side.

### Requisitos

- Navegador moderno com suporte a ES6
- Conexão com internet (para fonts do Google)

### Como Executar

1. Clone ou baixe o repositório
2. Abra `index.html` em seu navegador
3. Pronto! A aplicação está funcional

## 📱 Compatibilidade

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🌱 Dicas de Sustentabilidade

Com base nos dados do projeto:

1. **Trem** é o transporte com menor emissão (0.041 kg CO₂/km)
2. **Carro Elétrico** emite 73% menos CO₂ que carros a gasolina
3. **Ônibus** é 2x mais eficiente que carro a gasolina
4. **Voar** emite 6x mais CO₂ por km do que ferrovias

## 👨‍💻 Desenvolvimento

### Padrão de Código

- Sem dependências externas (Vanilla JavaScript)
- Padrão de módulos globais (objetos estilo namespace)
- Funções puras para cálculos
- Validação em múltiplas camadas
- Comentários documentando cada função

### Logs do Console

A aplicação registra eventos importantes no console para debugging:

- ✅ Inicialização bem-sucedida
- ⚠️ Avisos de dados não encontrados
- ❌ Erros e validações falhadas

## 📈 Futuras Melhorias

- [ ] Incluir mais cidades brasileiras
- [ ] Adicionar rotas internacionais
- [ ] Salvar histórico de cálculos
- [ ] Gráficos comparativos de emissões
- [ ] Integração com APIs de distância real
- [ ] Modo offline com Progressive Web App
- [ ] Compartilhamento de resultados
- [ ] Dashboard de impacto ambiental acumulado

## 📄 Licença

Este projeto foi desenvolvido como parte de um desafio DIO (Digital Innovation One).

## 👤 Autor

Desenvolvido com ❤️ por **Thaís Mendes Ramalho**

Com suporte de **GitHub Copilot** 🤖

## 📞 Suporte

Para dúvidas ou sugestões sobre o projeto, entre em contato ou abra uma issue.

---

**Viajem sustentavelmente! 🌍🚀**

_"A melhor viagem é aquela que deixa o menor rastro de carbono."_
