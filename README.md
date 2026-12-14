# Processamento de Imagens

Aplicação desktop para Windows que demonstra filtros digitais, operações aritméticas e lógicas, transformações geométricas, equalização por histograma e o Gato de Arnold.

A interface permite carregar duas imagens, selecionar o processamento desejado e visualizar o resultado em uma prévia gráfica.

## Funcionalidades

### Filtros

Os filtros podem ser agrupados em suavização, realce de bordas e transformação de intensidade. Exceto o negativo, os filtros gama e o logaritmo, que percorrem toda a imagem, os filtros espaciais abaixo processam a região interior com máscara 3×3 e mantêm os pixels da borda com o valor original.

#### Média

Suaviza a imagem calculando a média aritmética dos nove pixels da vizinhança 3×3, incluindo o pixel central. Como cada valor é dividido por 9 antes da soma, a implementação aplica uma máscara uniforme.

- **Categoria:** suavização.
- **Efeito:** reduz ruído e detalhes finos.
- **Trade-off:** também suaviza bordas e pode causar leve borramento.
- **Máscara:** todos os nove elementos valem 1/9.

#### Mediana

Ordena os nove níveis de cinza da vizinhança 3×3 e substitui o pixel central pelo quinto elemento, isto é, pela mediana.

- **Categoria:** suavização não linear.
- **Efeito:** remove ruído impulsivo, como pontos claros ou escuros isolados.
- **Diferença da média:** preserva melhor contornos, pois não cria novos valores baseados em uma média dos vizinhos.

#### Passa alta

Realça regiões onde há grandes mudanças de intensidade usando uma máscara Laplaciana 3×3. O centro recebe peso 8 e os oito vizinhos recebem peso -1.

```text
-1  -1  -1
-1   8  -1
-1  -1  -1
```

- **Categoria:** realce de bordas e detalhes.
- **Efeito:** fortalece bordas, ruídos e texturas.
- **Limitação:** não suaviza a imagem antes do realce; o ruído pode ser amplificado.
- **Escala:** valores menores que 0 ou maiores que 255 são limitados ao intervalo válido.

#### Prewitt

Calcula diferenças horizontais e verticais por meio de máscaras 3×3 com soma de cada direção. O operador usa três valores em cada linha ou coluna sem ponderação central.

- **Categoria:** detecção de bordas.
- **Efeito:** produz bordas em direções horizontal e vertical.
- **Resultado:** a magnitude é formada pela soma dos valores absolutos das duas componentes.
- **Características:** é uma estimativa mais simples e geralmente menos sensível a diferenças locais que o Sobel.

#### Sobel

Combina duas máscaras 3×3, uma para variações horizontais e outra para verticais. Os pixels centrais de cada linha recebem maior peso, reduzindo a sensibilidade ao ruído em relação ao operador Prewitt.

- **Categoria:** detecção de bordas.
- **Efeito:** realça contornos com maior estabilidade.
- **Resultado:** a implementação soma as magnitudes absolutas dos gradientes X e Y.
- **Escala:** o resultado é limitado entre 0 e 255.

#### Gradiente

Calcula uma aproximação simples comparando o pixel central com os vizinhos à direita e abaixo:

```text
gradiente = (central - vizinho abaixo)
          + (central - vizinho à direita)
```

- **Categoria:** detecção de variações locais.
- **Efeito:** enfatiza mudanças de intensidade nas direções consideradas.
- **Observação:** a implementação usa uma janela deslocada de forma específica e não calcula uma magnitude vetorial completa.

#### Gradiente cruzado

Compara pares de pixels diagonais opostos:

```text
gradiente = (central - diagonal inferior direita)
          + (vizinho à direita - vizinho abaixo)
```

- **Categoria:** detecção de mudanças diagonais.
- **Efeito:** realça transições que aparecem ao longo das diagonais da imagem.
- **Observação:** os dois pares são somados e o valor final é limitado ao intervalo [0, 255].

#### Alto reforço

Aplica uma máscara de realce em que o centro recebe peso `(9 × A - 1)` e os vizinhos recebem peso -1. O parâmetro `A` deve ser maior ou igual a 1, conforme a validação exibida pela interface.

```text
-1  -1  -1
-1  9A-1 -1
-1  -1  -1
```

- **Categoria:** realçamento de alta frequência.
- **Efeito:** combina a presença das bordas com uma resposta dependente de `A`.
- **Parâmetro:** quanto maior o valor de `A`, maior a influência do pixel central no resultado.
- **Escala:** valores fora de [0, 255] são truncados.

#### Negativo

Inverte cada nível de cinza pela operação `s = 255 - r`.

- **Categoria:** transformação pontual.
- **Efeito:** claras tornam-se escuras e vice-versa.
- **Aplicação:** útil para visualizar detalhes em regiões claras ou escurecidas.
- **Implementação:** percorre todos os pixels, incluindo as bordas.

#### Correção gama

Aplica uma função exponencial e um fator multiplicativo:

```text
s = 2 × r^gamma
```

- **Categoria:** transformação não linear de intensidade.
- **Intervalo orientado pela interface:** `0 ≤ gamma ≤ 1`.
- **Efeito:** comprime ou realça faixas de intensidade conforme o parâmetro.
- **Limitação:** valores maiores que 255 são limitados a 255.
- **Observação:** a fórmula implementada inclui o fator `2`, por isso não é uma correção gama normalizada usual de `r^gamma`.

#### Transformação logarítmica

Expande regiões com intensidades baixas por meio de uma função logarítmica:

```text
s = c × log10(r + 1)
```

- **Categoria:** transformação pontual.
- **Parâmetro:** `c` é uma constante fornecida pelo usuário para ajustar a amplitude.
- **Efeito:** aumenta a visibilidade de detalhes em regiões muito escuras.
- **Justificativa:** o logaritmo cresce rapidamente para valores baixos e mais lentamente para valores altos.
- **Limitação:** valores maiores que 255 são limitados a 255.

### Operações numéricas

- Soma
- Subtração
- Multiplicação
- Divisão
- AND
- OR
- XOR

### Operações geométricas

- Escala
- Rotação
- Cisalhamento
- Translação

### Outros recursos

- Gato de Arnold para transformação iterativa da imagem.
- Exibição de histogramas.
- Equalização de imagem com base no histograma.
- Carregamento de uma ou duas imagens, conforme a operação selecionada.

## Tecnologias

- C#
- Windows Forms
- .NET Framework 4.5
- GDI/System.Drawing
- Visual Studio

## Estrutura do projeto

```text
ProcessamentoImg/
├── Control/             # Gerenciamento dos filtros e operações
├── Model/               # Representação da imagem
├── View/                # Interface Windows Forms
├── Properties/          # Recursos e configurações
└── scr/                 # Imagens PGM de exemplo
imagens/                # Arquivos de imagem disponíveis
ProcessamentoImg.sln    # Solution do Visual Studio
```

## Pré-requisitos

- Windows.
- Visual Studio com suporte a aplicações desktop .NET Framework.
- **.NET Framework 4.5** ou uma versão compatível instalada.

## Como executar

### Visual Studio

1. Abra `ProcessamentoImg.sln`.
2. Restaure os componentes necessários pelo Visual Studio.
3. Selecione a configuração `Debug`.
4. Execute o projeto com **Start** ou F5.

### MSBuild

Em um Developer Command Prompt:

```bat
msbuild ProcessamentoImg.sln /p:Configuration=Debug
```

O executável será gerado em `ProcessamentoImg\bin\Debug`.

## Como usar

1. Selecione uma opção em **Escolha uma opção**.
2. Escolha a operação específica no segundo menu, quando disponível.
3. Clique em **Carregar imagem** para selecionar o arquivo de entrada.
4. Para operações numéricas com duas imagens, carregue também a segunda imagem.
5. Informe os parâmetros solicitados, como ângulo, fatores de escala ou constantes.
6. Clique em **Aplicar** para visualizar o resultado.

Use vírgula como separador decimal nos parâmetros da interface. O projeto inclui imagens PGM de exemplo nas pastas `imagens` e `ProcessamentoImg\scr`.

## Formatos e observações

- Os arquivos PGM são suportados pelo leitor incluso no projeto.
- O carregamento utiliza um diálogo padrão do Windows para seleção de arquivos.
- Operações que exigem duas imagens mostram uma segunda área de pré-visualização.
- Alguns filtros alteram as bordas da imagem ou dependem da intensidade e do tamanho dos pixels.

## Licença

Este projeto está licenciado sob a **Apache License 2.0**. Consulte o arquivo [LICENSE](LICENSE) para os termos completos.

