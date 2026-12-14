
# Virtual Memory

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Pthreads](https://img.shields.io/badge/POSIX-Pthreads-6A5ACD?style=flat-square)

Simulador de memória virtual desenvolvido em C durante a graduação em Ciência da Computação na CESAR School.

O projeto simula a tradução de endereços virtuais em físicos utilizando paginação, tabela de páginas e TLB, com implementação dos algoritmos de substituição FIFO e LRU.

## Funcionamento

O programa recebe um arquivo contendo endereços virtuais e realiza a tradução de cada endereço para sua posição correspondente na memória física.

A tradução é realizada através da consulta à TLB e à tabela de páginas. Caso a página não esteja presente na memória física, ela é carregada a partir do backing store.

A busca na TLB utiliza Pthreads, com uma thread para cada entrada e sincronização através de `pthread_join()`.

### Configuração da memória

| Parâmetro | Valor |
|---|---:|
| Endereço virtual | 16 bits |
| Memória virtual | 64 KiB |
| Memória física | 32 KiB |
| Páginas | 256 |
| Frames | 128 |
| Tamanho da página | 256 bytes |
| Entradas da TLB | 16 |

Os endereços virtuais são divididos em 8 bits para o número da página e 8 bits para o offset.

### Políticas de substituição

- **FIFO (First In, First Out):** substitui a entrada armazenada há mais tempo.
- **LRU (Least Recently Used):** substitui a entrada utilizada menos recentemente.

As políticas de substituição de páginas e da TLB podem ser configuradas de forma independente.

## Estrutura do projeto

```text
Virtual-Memory/
├── vm.c
├── Makefile
├── BACKING_STORE.bin
├── addresses.txt
├── evidencias.log
├── aao.pdf
└── README.md
```

## Compilação e execução

É necessário ter um compilador C com suporte a Pthreads e o Make instalado.

```bash
git clone https://github.com/arthurdalmeida/Virtual-Memory.git
cd Virtual-Memory
make
```

O programa recebe três argumentos: o arquivo de endereços, a política de substituição de páginas e a política de substituição da TLB.

```bash
./vm addresses.txt fifo fifo
./vm addresses.txt fifo lru
./vm addresses.txt lru fifo
./vm addresses.txt lru lru
```

O arquivo `BACKING_STORE.bin` deve estar presente no diretório de execução.

Para remover o executável:

```bash
make clean
```

## Resultados

Os endereços traduzidos e seus respectivos valores na memória são registrados no arquivo `correct.txt`.

Ao final da execução, são calculadas as seguintes métricas:

- Total de endereços traduzidos;
- Quantidade e taxa de page faults;
- Quantidade e taxa de TLB hits.

Essas métricas permitem comparar o comportamento das diferentes políticas de substituição utilizando o mesmo conjunto de endereços.

## Conceitos aplicados

- Gerenciamento de memória virtual
- Paginação e tradução de endereços
- Translation Lookaside Buffer (TLB)
- Algoritmos de substituição FIFO e LRU
- Programação concorrente com Pthreads
- Manipulação de arquivos binários
