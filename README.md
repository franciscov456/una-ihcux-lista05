Resumo das Heurísticas Aplicadas no Código
1. Heurística: Visibilidade do Status do Sistema

O sistema informa claramente ao usuário o que está acontecendo durante o processo de conversão. Isso evita incertezas e melhora a percepção de funcionamento.
Aplicações no código:

Exibição do título e versão do sistema logo no início.
Mensagens informativas durante o processamento:
"[SISTEMA]: Conectando ao Banco Central..."
"[SISTEMA]: Calculando taxas..."
Uso de animação com "..." e Thread.Sleep() para mostrar progresso.
Essas ações tornam o processo mais transparente e compreensível, reforçando que o sistema está ativo.
2. Heurística: Prevenção de Erros

O código evita que o programa termine inesperadamente e orienta o usuário quando algo dá errado.
Aplicações no código:

Uso de try-catch para capturar entradas inválidas.
Tratamento de erros de conversão de texto para número:
Exemplo: quando o usuário digita letras, símbolos ou deixa vazio.
Mensagem de erro clara e educativa:
"Entrada inválida! Use apenas números e vírgula para decimais."
Realce visual de erro com Console.BackgroundColor = ConsoleColor.Red.
Essas estratégias evitam falhas e guiam o usuário a corrigir o problema.
3. Heurística: Estética e Design Minimalista

O sistema mantém apenas informações essenciais na tela, com visual limpo e organizado.
Aplicações no código:

Cabeçalho destacado com cores apenas onde faz sentido.
Separadores visuais (-------------------------------------------) para organizar a saída.
Exibição simples e objetiva do resultado:
VALOR CONVERTIDO: $ 00.00
Uso de cores como verde para sucesso, amarelo no título e vermelho somente para erros.
Ausência de excesso de textos técnicos ou informações desnecessárias.
Isso facilita a leitura e deixa o fluxo mais agradável e direto ao ponto.


<img width="1200" height="693" alt="image" src="https://github.com/user-attachments/assets/6815a885-cc87-439a-8c3c-90182208ccb8" />

