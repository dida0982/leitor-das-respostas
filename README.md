# Leitor das respostas

Página que lê em voz alta, em português do Brasil, respostas de texto (por exemplo, as respostas de um assistente de IA). Enquanto lê, ela marca a palavra que está sendo falada. É um único arquivo HTML: não precisa de instalação, servidor ou conta, e nada do que você lê é enviado para a internet.

![Leitor das respostas no computador, lendo uma resposta com a palavra atual marcada em vermelho](prints/desktop.png)

## Para que serve no dia a dia

- **Estudar ouvindo:** transforme resumos, explicações e listas de revisão em áudio e ouça no trânsito, na academia ou enquanto arruma a casa.
- **Descansar os olhos:** depois de horas de tela, ouvir uma resposta longa cansa menos do que ler.
- **Acessibilidade:** ajuda quem tem dislexia, baixa visão, TDAH ou simplesmente entende melhor ouvindo.
- **Revisar o que foi combinado:** guarde as respostas importantes do dia (tarefas, planos, instruções) e ouça de novo quando precisar.
- **Acompanhar a leitura:** como a palavra atual fica marcada, dá para ler e ouvir ao mesmo tempo, o que ajuda a manter o foco.

## Recursos

- Lista de respostas à esquerda, numeradas, com título e data.
- Leitura em voz alta com a **palavra atual destacada** em vermelho e as já lidas em cinza.
- **Clique em qualquer palavra** para começar a ler a partir dela.
- Barra de progresso com tempo decorrido e tempo total estimado: arraste para ir a qualquer ponto.
- Botões **voltar 10 s**, **Ouvir/Pausar** e **avançar 10 s**.
- **Velocidade** de 0,75x a 2x e escolha da **voz**, com preferência pelas vozes naturais em pt-BR (Google, Microsoft "Online (Natural)").
- Atalhos: `Espaço` pausa e continua, `←` volta 10 s, `→` avança 10 s.
- Velocidade e voz ficam salvas no navegador (`localStorage`).
- Tema claro e escuro automático, e layout adaptado para celular.

<p align="center"><img src="prints/celular.png" alt="Leitor das respostas no celular" width="320"></p>

## Como usar

1. Baixe o arquivo `index.html` (ou clone o repositório) e abra no **Chrome** ou no **Edge**.
2. Escolha uma resposta na lista.
3. Clique em **Ouvir**. Para começar de um ponto específico, clique na palavra.

### Colocar as suas próprias respostas

As respostas ficam numa lista no começo do `<script>`, dentro do `index.html`:

```js
const respostas = [
  {titulo: "Título da resposta", quando: "09/12/2026", texto: `Primeiro parágrafo.

- Um item de lista
- Outro item

Último parágrafo.`},
  // ...as mais novas ficam no topo
];
```

- Parágrafos são separados por uma linha em branco.
- Linhas que começam com `- ` viram itens de lista.
- A resposta mais nova fica em primeiro lugar e recebe o número mais alto.

## Como funciona

- **Voz:** usa a Web Speech API (`speechSynthesis`), que já vem no navegador. Por isso funciona sem internet nem chave de API, e cada sistema oferece vozes diferentes.
- **Trechos:** o texto é dividido em frases, e cada frase é falada separadamente. Assim o Chrome não corta falas longas, e pausar ou pular fica preciso.
- **Palavra destacada:** o evento `onboundary` informa a posição (`charIndex`) da palavra falada. A página procura essa posição numa lista ordenada (busca binária) e marca a palavra correspondente.
- **Tempo e pulos:** como a fala não tem relógio, o tempo é estimado em cerca de 14,5 caracteres por segundo na velocidade 1x. Pular ±10 s anda esse tanto de caracteres e recomeça do início da palavra.
- **Falas canceladas:** um contador de "token" descarta os eventos de falas antigas quando você pausa, pula ou troca de resposta.

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo, sem dependências. A fonte Archivo vem do Google Fonts; sem internet, a página usa a fonte do sistema.

## Projeto relacionado

[Leitor de Texto](https://github.com/dida0982/leitor-de-texto): extensão do Chrome que lê em voz alta qualquer texto selecionado em qualquer site.

## Licença

MIT. Veja [LICENSE](LICENSE).
