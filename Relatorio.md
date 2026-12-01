# Laboratório - Uso Consciente de Assistentes de IA
## Aluna Beatriz Guayanaz

# Parte 1 - Escolha da ferramente
IA a ser utilizada: ChatGPT
Data de Uso: 1/12/2026
Versão gratuita
Link para conversa:

# Parte 2 - Explicação conceitual
Pergunta 1: "Explique o que são structs e ponteiros em C"
Pergunta 2 (Mais elaborada): "Irei fazer uma prova de algoritmos e programação e estou estudando os conteúdos de structs e ponteiros em C, gostaria que você me explicasse estes dois assuntos com exemplos práticos e questões de prova"
Diferenças entre as duas respostas: A resposta para a primeira pergunta foi bem mais ampla, com pouco aprofudamento. A segunda resposta, no entanto, já foi bem mais guiada e específica para atender o meu contexto e objetivo.

# Parte 3 - Geração de código
Prompt: "Você pode realizar a geração de um pequeno programa? Não tenho preferência por nenhuma linguagem."
Código gerado:

#include <stdio.h>

struct Aluno {
    int matricula;
    float nota;
};

void alteraNota(struct Aluno *a, float novaNota) {
    a->nota = novaNota;
}

void imprimeAluno(struct Aluno a) {
    printf("\nMatricula: %d\n", a.matricula);
    printf("Nota: %.2f\n", a.nota);
}

int main() {
    struct Aluno aluno1 = {1234, 7.5};

    struct Aluno *p = &aluno1;

    printf("Dados iniciais:");
    imprimeAluno(aluno1);

    alteraNota(p, 9.0);

    printf("\nDados apos alteracao:");
    imprimeAluno(aluno1);

    printf("\nAcessando pela seta: %.2f\n", p->nota);

    return 0;
}
Explicação do código: O código gerado contém 2 funções além da main, e uma struct. A struct agrupa as informações sobre o aluno, a função alteraNota muda o valor da nota do aluno, e a função imprimeAluno apenas imprime as informações da struct Aluno. Na main, é possivel ver a criação da variável aluno1 do tipo Aluno com suas devidas informações, tanto como o número da matrícula e o valor da nota. As funções auxiliares à main são usadas através da variável aluno1, e esse programa tem como intuito mudar o valor da nota de um aluno.
Análise crítica da solução: É um código simples e que, a IA escolheu esse programa, devido às conversas anteriores, em que eu pedia a explicação de structs e ponteiros em C.

