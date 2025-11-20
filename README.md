
---

## **1) Función conceptual `GenerarEDTSSQL()`**

```
func GenerarEDTSSQL():

    Definir atributos:
        - Para identificadores: nombre.lexema, nombre.tipo, nombre.esTabla
        - Para columnas: col.tipo, col.esValida
        - Para expresiones: expr.tipo, expr.valor
        - Para cláusulas: clausula.listaColumnas, clausula.condiciones

    Definir gramática:
        S → Sentencia

        Sentencia →
              SelectStmt     { generarCodigoSelect() }
            | InsertStmt     { validarColumnas(); genInsert() }
            | UpdateStmt     { validarAsignaciones(); genUpdate() }
            | DeleteStmt     { genDelete() }

        SelectStmt →
            SELECT ListaCols FROM ID
                { verificarTabla(ID.lexema);
                  ListaCols.columnas → atributo sintetizado }

        ListaCols →
              ID                       { columnas = [ID] }
            | ListaCols ',' ID         { columnas = ListaCols + [ID] }

        Condicion →
              ID '=' Valor             { validarTipo(ID, Valor) }
            | ID '>' Valor             { validarTipo(ID, Valor) }

        InsertStmt →
            INSERT INTO ID '(' ListaCols ')' VALUES '(' ListaVals ')'
            { verificarCorrespondencia(ListaCols, ListaVals); }

        UpdateStmt →
            UPDATE ID SET Asignaciones Condicional

        DeleteStmt →
            DELETE FROM ID Condicional

    Retornar la gramática con acciones semánticas integradas.
```

---

# **2. Gramática para un lenguaje que calcule el producto punto entre matrices**


---

## **Gramática MatrixLang.g4**

```
grammar MatrixLang;

// =======================
// Parser rules
// =======================

program
    : stmtList EOF
    ;

stmtList
    : stmtList stmt
    | stmt
    ;

stmt
    : declMat ';'
    | assignElem ';'
    | assignMat ';'
    | printStmt ';'
    ;

// mat A[2][3];
declMat
    : MAT ID '[' INT ']' '[' INT ']'
    ;

// A[0][0] = 5;
assignElem
    : ID '[' INT ']' '[' INT ']' '=' expr
    ;

// C = A * B;
assignMat
    : ID '=' ID '*' ID
    ;

// print(C);
printStmt
    : PRINT '(' ID ')'
    ;

// =======================
// Expresiones (SIN AMBIGÜEDAD)
// =======================

expr
    : multExpr
    ;

multExpr
    : addExpr (('*'|'/') addExpr)*
    ;

addExpr
    : atom (('+'|'-') atom)*
    ;

atom
    : INT
    | ID
    | '(' expr ')'
    ;

// =======================
// Lexer rules
// =======================

MAT     : 'mat';
PRINT   : 'print';

ID      : [a-zA-Z_][a-zA-Z_0-9]*;
INT     : [0-9]+;

WS      : [ \t\r\n]+ -> skip;

COMMENT
    : '//' ~[\r\n]* -> skip
    ;
```

---

# **3. Implementación en ANTLR con Python**

### **Generación del código**

```
antlr4 -Dlanguage=Python3 MatrixLang.g4
```

Esto crea el lexer, parser y visitor.

### **Ejecución del programa**

Dentro de la carpeta del proyecto, ejecutar:

```
python main.py
```

El programa inicia un **REPL**:

```
=== MatrixLang Interpreter REPL ===
Escriba 'exit' para salir.
>
```

El usuario puede escribir instrucciones línea por línea.

---

## **Explicación breve del código**

* El visitor maneja:

  * creación de matrices
  * asignación por índice
  * multiplicación de matrices con validación de dimensiones
  * impresión formateada

* El REPL permite ejecutar instrucciones indefinidamente hasta escribir `exit`.

---

## **Pruebas ejecutadas en el REPL**

### **1. 2×2**

```
mat A[2][2];
mat B[2][2];
A[0][0] = 1;
A[0][1] = 2;
A[1][0] = 3;
A[1][1] = 4;
B[0][0] = 5;
B[0][1] = 6;
B[1][0] = 7;
B[1][1] = 8;
C = A * B;
print(C);
```

Salida:

```
[19, 22]
[43, 50]
```

---

### **2. 3×3 con expresiones**

```
mat A[3][3];
mat B[3][3];
A[0][0] = 1 + 2 * 3;
A[0][1] = (10 - 4) / 2;
A[0][2] = 3 * (2 + 1);
A[1][0] = 2 * 2 * 2;
A[1][1] = (5 + 5) - (3 + 1);
A[1][2] = 100 / (5 * 4);
A[2][0] = 7;
A[2][1] = 8;
A[2][2] = 9;
B[0][0] = 1;
B[0][1] = 2;
B[0][2] = 3;
B[1][0] = 4;
B[1][1] = 5;
B[1][2] = 6;
B[2][0] = 7;
B[2][1] = 8;
B[2][2] = 9;
C = A * B;
print(C);
```

Salida:

```
[84.0, 105.0, 126.0]
[67.0, 86.0, 105.0]
[102, 126, 150]
```

---

### **3. 2×3 por 3×2**

```
mat E[2][3];
mat F[3][2];
E[0][0] = 1;
E[0][1] = 2;
E[0][2] = 3;
E[1][0] = 4;
E[1][1] = 5;
E[1][2] = 6;
F[0][0] = 7;
F[0][1] = 8;
F[1][0] = 9;
F[1][1] = 10;
F[2][0] = 11;
F[2][1] = 12;
G = E * F;
print(G);
```

Salida:

```
[58, 64]
[139, 154]
```

---

### **4. Multiplicación por matriz identidad**

```
mat I[3][3];
mat X[3][3];
I[0][0] = 1;
I[1][1] = 1;
I[2][2] = 1;
X[0][0] = 4; X[0][1] = 5; X[0][2] = 6;
X[1][0] = 7; X[1][1] = 8; X[1][2] = 9;
X[2][0] = 1; X[2][1] = 2; X[2][2] = 3;
Y = I * X;
print(Y);
```

Salida:

```
[4, 5, 6]
[7, 8, 9]
[1, 2, 3]
```

---

