# Laboratório - Uso Consciente de Assistentes de IA
## Aluna Beatriz Guayanaz

# Parte 1 - Escolha da ferramente
IA a ser utilizada: ChatGPT\
Data de Uso: 1/12/2026\
Versão gratuita\
Link para conversa: https://chatgpt.com/share/6b0ec72a-d4ac-83e9-8217-6817bbc721ca\

# Parte 2 - Explicação conceitual
Pergunta 1: "Explique o que são structs e ponteiros em C"\
Pergunta 2 (Mais elaborada): "Irei fazer uma prova de algoritmos e programação e estou estudando os conteúdos de structs e ponteiros em C, gostaria que você me explicasse estes dois assuntos com exemplos práticos e questões de prova"\
Diferenças entre as duas respostas: A resposta para a primeira pergunta foi bem mais ampla, com pouco aprofudamento. A segunda resposta, no entanto, já foi bem mais guiada e específica para atender o meu contexto e objetivo.\

# Parte 3 - Geração de código
Prompt: "Você pode realizar a geração de um pequeno programa? Não tenho preferência por nenhuma linguagem."\
Código gerado:\

#include <stdio.h>\

struct Aluno {\
    int matricula;\
    float nota;\
};\

void alteraNota(struct Aluno *a, float novaNota) {\
    a->nota = novaNota;\
}\

void imprimeAluno(struct Aluno a) {\
    printf("\nMatricula: %d\n", a.matricula);\
    printf("Nota: %.2f\n", a.nota);\
}\

int main() {\
    struct Aluno aluno1 = {1234, 7.5};\

    struct Aluno *p = &aluno1;\

    printf("Dados iniciais:");\
    imprimeAluno(aluno1);\

    alteraNota(p, 9.0);\

    printf("\nDados apos alteracao:");\
    imprimeAluno(aluno1);\

    printf("\nAcessando pela seta: %.2f\n", p->nota);\

    return 0;\
}\
Explicação do código: O código gerado contém 2 funções além da main, e uma struct. A struct agrupa as informações sobre o aluno, a função alteraNota muda o valor da nota do aluno, e a função imprimeAluno apenas imprime as informações da struct Aluno. Na main, é possivel ver a criação da variável aluno1 do tipo Aluno com suas devidas informações, tanto como o número da matrícula e o valor da nota. As funções auxiliares à main são usadas através da variável aluno1, e esse programa tem como intuito mudar o valor da nota de um aluno.\
Análise crítica da solução: É um código simples e que, a IA escolheu esse programa, devido às conversas anteriores, em que eu pedia a explicação de structs e ponteiros em C.\

Novo prompt: "Você pode refazer esse programa como um programador experiente, com exemplos de entrada e saída e com comentários?"\
Novo código gerado:\


#include <stdio.h>
#include <string.h>

// Define a estrutura que representa um aluno
struct Aluno {
    int matricula;
    char nome[100];
    float nota;
};

// Recebe um ponteiro para o aluno e altera sua nota.
// Como recebe o endereco do aluno, modifica a estrutura original.
void alterarNota(struct Aluno *aluno, float novaNota) {
    aluno->nota = novaNota;
}

// Recebe uma estrutura por valor e exibe seus dados.
// Como a funcao apenas consulta os dados, nao precisa de ponteiro.
void exibirAluno(struct Aluno aluno) {
    printf("\n--- Dados do aluno ---\n");
    printf("Matricula: %d\n", aluno.matricula);
    printf("Nome: %s", aluno.nome);
    printf("Nota: %.2f\n", aluno.nota);
}

// Verifica se uma nota esta dentro do intervalo permitido.
int notaValida(float nota) {
    return nota >= 0.0 && nota <= 10.0;
}

int main() {
    // Declaracao de uma variavel do tipo struct Aluno
    struct Aluno aluno1;

    // Declaracao de um ponteiro para struct Aluno
    struct Aluno *pAluno = &aluno1;

    printf("=== Cadastro de aluno ===\n");

    // Leitura da matricula
    printf("Digite a matricula: ");
    scanf("%d", &aluno1.matricula);

    // Limpa o caractere de quebra de linha deixado pelo scanf
    getchar();

    // Leitura do nome
    printf("Digite o nome: ");
    fgets(aluno1.nome, sizeof(aluno1.nome), stdin);

    // Remove o '\n' do nome, caso tenha sido armazenado
    aluno1.nome[strcspn(aluno1.nome, "\n")] = '\0';

    // Leitura e validacao da nota
    do {
        printf("Digite a nota (0 a 10): ");
        scanf("%f", &aluno1.nota);

        if (!notaValida(aluno1.nota)) {
            printf("Nota invalida! Digite uma nota entre 0 e 10.\n");
        }

    } while (!notaValida(aluno1.nota));

    // Exibe os dados cadastrados
    exibirAluno(aluno1);

    // Alteracao da nota utilizando o ponteiro
    float novaNota;

    printf("\nDigite a nova nota: ");
    scanf("%f", &novaNota);

    // Valida a nova nota antes de alterar
    if (notaValida(novaNota)) {
        alterarNota(pAluno, novaNota);

        printf("\nNota alterada com sucesso!\n");
    } else {
        printf("\nNota invalida. A nota anterior foi mantida.\n");
    }

    // Exibe novamente os dados para mostrar a alteracao
    exibirAluno(aluno1);

    // Demonstra o acesso a um campo por meio do ponteiro
    printf("\nNota acessada pelo ponteiro: %.2f\n", pAluno->nota);

    return 0;
}
Exemplos de entrada e saída\
Exemplo 1 — Execução normal\
Entrada do usuário\

Digite a matricula: 2026101\
Digite o nome: Maria Silva\
Digite a nota (0 a 10): 7.5\
Digite a nova nota: 9.0\

Saída do programa\

=== Cadastro de aluno ===\

--- Dados do aluno ---\
Matricula: 2026101\
Nome: Maria Silva\
Nota: 7.50\

Nota alterada com sucesso!\

--- Dados do aluno ---\
Matricula: 2026101\
Nome: Maria Silva\
Nota: 9.00\

Nota acessada pelo ponteiro: 9.00\

Exemplo 2 — Nota inválida no cadastro\
Entrada do usuário\

Digite a matricula: 2026102\
Digite o nome: Pedro Souza\
Digite a nota (0 a 10): 12\
Digite a nota (0 a 10): -2\
Digite a nota (0 a 10): 8.5\
Digite a nova nota: 11\

Saída do programa\
\
Nota invalida! Digite uma nota entre 0 e 10.\
Nota invalida! Digite uma nota entre 0 e 10.\

--- Dados do aluno ---\
Matricula: 2026102\
Nome: Pedro Souza\
Nota: 8.50\

Nota invalida. A nota anterior foi mantida.\

--- Dados do aluno ---\
Matricula: 2026102\
Nome: Pedro Souza\
Nota: 8.50\

Nota acessada pelo ponteiro: 8.50\

1. As respostas diferem, principalmente pelo nível de complexidade.\
2. O assistente de IA foi fiel.\
3. Foi compreendido a solução, ainda mais com os comentários no programa.\
4. A verificação se dá por meio dos exemplos de entrada e saída e pela leitura do código.\


