# CLAUDE.md - AI Assistant Guide

## Repository Overview

This is a **JavaScript algorithms learning repository** that implements classic sorting and searching algorithms. The codebase is organized by lessons (aulas in Portuguese) and uses a book pricing dataset as example data throughout.

**Language**: JavaScript (Node.js)
**Purpose**: Educational - learning and practicing algorithm implementations

## Codebase Structure

```
algoritmos/
├── aula1/                    # Lesson 1 - Basic Sorting
│   ├── Algoritmos1/          # Selection Sort & Insertion Sort
│   │   ├── listaLivros.js    # Sample data (book prices)
│   │   ├── menorValor.js     # Find minimum value helper
│   │   ├── selectionSort.js  # Selection Sort implementation
│   │   ├── insertionSort.js  # Insertion Sort implementation
│   │   └── troca.js          # Swap helper function
│   └── Algoritmos2/          # Merge Lists
│       ├── arrays.js         # Sample data arrays
│       └── index.js          # Merge two sorted lists
├── aula2/                    # Lesson 2 - Merge Sort
│   ├── array2.js             # Sample data
│   └── index.js              # Merge Sort implementation
├── aula3/                    # Lesson 3 - Quick Sort
│   ├── array.js              # Sample data
│   ├── encontraMenores.js    # Pivot helpers & swap function
│   └── quickSort.js          # Quick Sort implementation
└── aula4/                    # Lesson 4 - Binary Search
    ├── arrayOrdenado.js      # Sorted sample data
    └── busca.js              # Binary Search implementation
```

## Algorithms Implemented

### Sorting Algorithms

| Algorithm | Location | Time Complexity | Description |
|-----------|----------|-----------------|-------------|
| Selection Sort | `aula1/Algoritmos1/selectionSort.js` | O(n²) | Finds minimum and swaps to front |
| Insertion Sort | `aula1/Algoritmos1/insertionSort.js` | O(n²) | Builds sorted array one element at a time |
| Merge Sort | `aula2/index.js` | O(n log n) | Divide and conquer with merge |
| Quick Sort | `aula3/quickSort.js` | O(n log n) avg | Partition around pivot |

### Search Algorithms

| Algorithm | Location | Time Complexity | Description |
|-----------|----------|-----------------|-------------|
| Binary Search | `aula4/busca.js` | O(log n) | Recursive divide and conquer search |

### Helper Functions

| Function | Location | Purpose |
|----------|----------|---------|
| `menorValor()` | `aula1/Algoritmos1/menorValor.js` | Find index of minimum value from position |
| `trocaLugar()` | `aula3/encontraMenores.js` | Swap two elements in array |
| `juntaListas()` | `aula1/Algoritmos2/index.js` | Merge two sorted lists |

## Data Structure Convention

All algorithms work with arrays of **book objects** with the following structure:

```javascript
{
  titulo: "JavaScript",  // Book title (string)
  preco: 25              // Book price (number)
}
```

Sorting/searching is performed based on the `preco` (price) property.

## Development Workflow

### Running Algorithms

Execute any algorithm file directly with Node.js:

```bash
# Run Selection Sort
node aula1/Algoritmos1/selectionSort.js

# Run Merge Sort
node aula2/index.js

# Run Quick Sort
node aula3/quickSort.js

# Run Binary Search
node aula4/busca.js
```

### Module System

The codebase uses **CommonJS modules** (`require`/`module.exports`):

```javascript
// Importing
const livros = require('./listaLivros');
const menorValor = require('../menorValor');

// Exporting
module.exports = functionName;
```

## Code Conventions

### Naming Conventions

- **Variables**: Portuguese camelCase (`posicaoAtual`, `livroMenorPreco`)
- **Functions**: Portuguese camelCase (`encontraMenores`, `trocaLugar`)
- **Files**: Portuguese camelCase (`listaLivros.js`, `arrayOrdenado.js`)

### Common Variable Names

| Portuguese | English | Usage |
|------------|---------|-------|
| `atual` | current | Current index/element |
| `esquerda` | left | Left pointer/index |
| `direita` | right | Right pointer/index |
| `menor` | smaller | Smaller value/index |
| `preco` | price | Price property |
| `titulo` | title | Title property |
| `pivo` | pivot | Pivot element (Quick Sort) |
| `meio` | middle | Middle index |

### Code Style

- Uses `let` and `const` (ES6+)
- Descriptive console.log statements for debugging
- Functions are typically defined before being called
- Comments explain algorithm steps in Portuguese

## Key Patterns

### Recursive Algorithms

Both Quick Sort and Binary Search use recursion:

```javascript
// Binary Search pattern
function busca(array, de, ate, valorBuscado) {
  const meio = Math.floor((de + ate) / 2);
  // Base case
  if (de > ate) return -1;
  // Recursive cases
  if (valorBuscado < atual.preco)
    return busca(array, de, meio - 1, valorBuscado);
  // ...
}
```

### In-Place Sorting

Selection Sort and Insertion Sort modify the array in place:

```javascript
livros[atual] = livroMenorPreco;
livros[menor] = livroAtual;
```

### Divide and Conquer

Merge Sort splits arrays and merges results:

```javascript
const parte1 = mergeSort(array.slice(0, meio));
const parte2 = mergeSort(array.slice(meio, array.length));
array = ordena(parte1, parte2);
```

## Notes for AI Assistants

### When Working on This Codebase

1. **Preserve the Portuguese naming convention** - This is intentional for learning
2. **Keep the educational focus** - Add comments explaining algorithm logic
3. **Maintain the book/price data structure** - Consistency across lessons
4. **Use CommonJS modules** - Match existing require/exports pattern

### Common Tasks

- **Adding a new algorithm**: Create in appropriate `aula` folder with sample data import
- **Modifying data**: Update the relevant array file (`listaLivros.js`, `array.js`, etc.)
- **Testing changes**: Run the file directly with `node filename.js`

### Potential Improvements to Suggest

- Add a `package.json` for npm scripts
- Add unit tests with Jest or Mocha
- Add JSDoc comments for better documentation
- Fix the bug in `quickSort.js` line 28 (`atualDireita.preco` should be `atualDireita`)
- Add ES modules support alongside CommonJS

## Dependencies

No external dependencies - pure JavaScript using Node.js built-in modules only.

## Additional Resources

- Excel comparison file: `aula1/Algoritmos1/Comparação-Algoritmos.xlsx` - Algorithm performance comparison
