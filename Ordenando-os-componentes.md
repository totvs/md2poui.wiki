Por padrão o `md2thf` ordena alfabeticamente os componentes conforme são encontrados nas pastas de origem informada.

Porém é possível definir a ordenação inserindo no início do nome da pasta o número da ordem que deseja criar.

Durante a criação do componente, a numeração do mesmo é removida automaticamente.

## Exemplo

```explorer
C:\
└── zoologico\
    └── 01-atracoes\
    │   ├── README.md
    └── 01-animais\
    │   └── 01-zebra\
    │   |   ├── README.md
    │   └── 02-leao\
    │   |   ├── README.md
    ├── README.md
```