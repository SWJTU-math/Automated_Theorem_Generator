---

# Automated Theorem Generator Δ1

**User Manual v1.2.1**

## System Requirements

- **Operating System:** Windows 10 or later
- **Memory:** Minimum 4 GB RAM (8 GB or more recommended)
- **Storage:** At least 100 MB of available space

## Program Overview

The Automated Theorem Generator is a tool based on the Triangle Standard Contradiction Separation. It can automatically generate theorems from logical literals or formulas provided by users. The program features a graphical user interface, is simple to operate, and is suitable for research, application and teaching.

## Version Description

- **Δ1 Version:** A theorem generator based on Triangle Standard Contradiction Separation. The fill strategy of this version differs from other versions; the specific differences are not covered in this manual.

## Features

- **Multi-Input Mode Support**
  - **Propositional Logic**
    - **Literal Mode:** Supports pure literal input of propositional variables and their negations (e.g., `p; ~q`). Can generate theorems in propositional logical form. Outputs FOF-style theorem clauses based on propositional inputs.
    - **Formula Mode:** Supports propositional formulas combined with conjunction `&`, disjunction `|`, and implication `=>` under the current propositional-mode constraints.
  - **First-Order Logic**
    - **Literal Mode:** Traditional literal input, such as `p(a);~q(f(X))`. Supports function terms, such as `f(a)`, `g(X,Y)`. Outputs CNF (Conjunctive Normal Form) format. The program imposes syntactic and consistency checks, but does not fix a particular semantics for literal-mode input.
    - **Formula Mode:** Supports logical formula input in TPTP fof format.
      - Supports quantifiers: universal quantifier `![X]:` and existential quantifier `?[X]:`.
      - Supports logical connectives: conjunction `&`, disjunction `|`, implication `=>`.
      - Supports complex formula structures, such as `![X]: (p(X) => q(X))`.
      - Outputs FOF (First-Order Formula) format.
  - **Higher-Order Logic**
    - **Literal Mode:** The literal notation may be interpreted uniformly in either a first-order or a higher-order setting. The same symbol-writing method is shared by first-order and higher-order readings of the generated theorems.
    - **Formula (THF) Mode:** Supports TPTP thf format, outputting THF (Typed Higher-Order Form).
      - Supports typed higher-order expressions with explicit type declarations.
      - Supports existentially closed higher-order formulas using the THF syntax of TPTP.
      - The current THF input support is explicitly limited to the standard Henkin-semantics setting.
      - The current automated THF generator is intentionally restricted to an ATP-friendly second-order fragment.
- **Enhanced Input Validation System**
  - Comprehensive Character Detection: Automatically detects and prompts for full-width characters.
  - Parentheses Matching Verification: Ensures all parentheses are correctly matched.
  - Predicate Format Validation: Validates predicate names and parameter formats.
  - Semantic Validation: Checks variable binding, predicate arity consistency, etc.
  - Set Validation: Ensures predicate uniqueness, no complementary pairs, etc.
  - **FOF Constraint Enforcement:** For Formula Mode inputs, the system enforces specific constraints:
    - The logical connectives `<=>` (biconditional) and the Boolean constants `true`/`false` are **prohibited**.
    - The negation operator `~` can only be used to modify atomic formulas, and must appear exclusively in the antecedent (left side) of an implication (`=>`). For example, `~p(X) => q(Y)` is permitted.
    - The two sides of an implication `=>` must be different atomic formulas. This prevents tautologies (e.g., `A => A`) and ensures no direct conflicts arise from both directions (`A => B` and `B => A`) or their negated forms (e.g., `~A => B` and `A => B`).
  - **Propositional Constraint Enforcement:** For Propositional Mode inputs, the system enforces specific propositional restrictions:
    - The logical connective `<=>` and the Boolean constants `true`/`false` are **prohibited**.
    - The negation operator `~` may only be applied directly to propositional variables.
    - If `~p` appears, it must occur as the antecedent of an implication of the form `~p => q`.
    - The two sides of an implication `=>` must be different propositional variables, and conflicting pairs such as `p => q` together with `q => p`, or `~p => q` together with `p => q`, are rejected.
  - **THF Constraint Enforcement:** For THF Mode inputs, the system enforces typed higher-order well-formedness and a restricted higher-order fragment for generated examples:
    - Type declarations must be provided before the first use of the corresponding symbols in exported THF problems.
    - Symbol application must respect declared arity; over-application such as applying a unary predicate to two arguments is rejected.
    - Generated THF examples are restricted to a second-order fragment with first-order object arguments plus one predicate argument of type `(T > $o)`.
    - The automated THF generator does not produce lambda abstractions or function-type arguments such as `(int > int)`.
- **Navigation and Export Features**
  - Paging Navigation: Supports paginated display of large amounts of results.
  - Batch Export: Supports batch export of theorems to files.
  - Custom Naming: Supports custom export filename prefixes.

## Input Rules

### Input Mode Switching

In the Generator tab of the application, you can switch input modes by combining the Logic Type tabs and the mode radio buttons below them:

1. **Propositional**
   - **Literal** (Propositional Literal Mode)
   - **Formula** (Propositional Formula Mode)
2. **First-Order**
   - **Literal** (First-Order Literal Mode)
   - **Formula** (First-Order Formula Mode)
3. **Higher-Order**
   - **Literal** (Higher-Order Literal Mode)
   - **Formula** (THF Formula Mode under standard Henkin semantics)

### Literal Mode Input Rules

- **Input Format**
  - Literals must follow propositional logic and first-order logic syntax: `Predicate(term1, term2, ...)`
  - Predicates must begin with a letter; letters, digits, and underscores are allowed.
  - Terms can be constants (e.g., `a`, `b`, `c`) or variables (e.g., `X`, `Y`, `Z`) or function terms (e.g., `f(X,Y)`, `g(X,Y,Z,U)`).
  - Negation is supported: prefix the predicate with `~` (e.g., `~p(a)`).
  - Compound terms are supported (e.g., `f(a,g(X,Y))`).
  - Only half-width characters are allowed in the input.
  - The same literal notation may also be read in a higher-order setting when the user wishes to interpret generated theorems at the higher-order level. In this program, the symbol-writing method is intentionally shared across these readings.
  - Literal-mode input is not assigned a special semantic restriction by the program. It may be used in different logical contexts as long as the input satisfies the mode's formal constraints.
- **Literal Mode Examples**
  - `p(a)`
  - `~q(b)`
  - `r(f(X))`
  - `s(g(a), h(b, c))`
  - `~t(f(g(X), Y), Z)`
- **Logical Interpretation**
  - In ordinary use, literal input can be understood as first-order logical input.
  - The same literal expressions may also be interpreted as higher-order logical expressions when the surrounding research context requires such a reading.
  - The program therefore keeps one shared symbol notation for literal input, rather than introducing separate symbol systems for first-order and higher-order use.
  - In particular, the program does not impose a dedicated semantics restriction on literal-mode input itself.

### Formula Mode Input Rules

- **Input Format**
  - Formula mode uses TPTP fof (first-order formula) format, supporting the following elements:
    - **Atomic Formulas**
      - `p(X)`  Predicate `p` with parameter `X`
      - `q(a, b)`  Predicate `q` with parameters `a` and `b`
      - `r(f(X), g(Y))`  Predicate `r` with function term parameters
    - **Logical Connectives**
      - `~p(X)`  Negation
      - `(p(X) & q(Y))`  Conjunction (AND)
      - `(p(X) | q(Y))`  Disjunction (OR)
      - `(p(X) => q(Y))`  Implication
      - **Note:** The biconditional `<=>` is not supported and will be rejected.
    - **Quantifiers**
      - `![X]: p(X)`  Universal quantifier: for all `X`, `p(X)` holds
      - `?[Y]: q(Y)`  Existential quantifier: there exists `Y` such that `q(Y)` holds
      - `![X,Y]: (p(X) & q(Y))`  Multiple variable quantifiers
    - **Compound Formulas**
      - `![X]: (p(X) => q(X))`  Quantifier combined with implication
      - `~(![X]: (p(X) => q(X)))`  Negation combined with quantifier
      - `(p(X) & q(Y)) => r(Z)`  Conjunction combined with implication
- **Formula Mode Rules**
  - Use semicolon `;` to separate multiple formulas.
  - Variable names in formulas must start with uppercase letters (e.g., `X`, `Y`, `Z`).
  - Constant names and function names must start with lowercase letters (e.g., `a`, `b`, `f`, `g`).
  - Predicate names must start with lowercase letters (e.g., `p`, `q`, `r`).
  - Use parentheses `()` to indicate formula precedence.
  - Use square brackets `[]` to indicate quantifier variable lists.
  - Only half-width characters are allowed.
  - The input first-order closed formulas should be satisfiable.
  - Among all input first-order closed formulas, there should not be complementary first-order closed formulas.
  - **FOF Constraints**
    - The logical connective `<=>` is **prohibited**.
    - The Boolean constants `true` and `false` are **prohibited**.
    - The negation operator `~` can only be used to directly modify an atomic formula and must appear strictly within the antecedent (left-hand side) of an implication.
    - The antecedent and consequent of an implication `=>` must be different atomic formulas.
- **Formula Mode Examples**
  - Valid: `p(a);![Y]: q(Y) => r(Y);?[Z]: s(Z) | t(Z)`
  - Valid (with constraints): `~p(X) => q(X)`
  - Invalid (biconditional): `p(a) <=> q(a)`
  - Invalid (negation in consequent): `p(X) => ~q(X)`
  - Invalid (same atom on both sides of implication): `p(a) => p(a)`

### Propositional Mode Input Rules

- **Input Format**
  - Propositional mode supports propositional literals and propositional formulas.
  - Propositional variables are written as identifiers such as `p`, `q`, `r1`.
  - Negation is written with `~`, for example `~p`.
  - Conjunction and disjunction are written with `&` and `|`.
  - Implication is written with `=>`.
  - Multiple inputs are separated by semicolons `;`.
- **Propositional Mode Rules**
  - The logical connective `<=>` is not allowed.
  - The Boolean constants `true` and `false` are not allowed.
  - The negation operator `~` may only apply directly to a propositional variable.
  - If `~p` appears in a formula, it must occur as the antecedent of an implication of the form `~p => q`.
  - The two sides of an implication `=>` must be different propositional variables, not compound formulas.
  - The input formulas must not contain both `p => q` and `q => p`, and must not contain both `~p => q` and `p => q`.
  - Different propositional formulas in the same input set must not share the same propositional variable symbols.
  - If the inputs are propositional literals, they must not contain identical literals or complementary literals.
  - Only half-width characters are allowed.
- **Propositional Mode Examples**
  - Valid literals: `p; ~q; r`
  - Valid formulas: `(p | ~q); (~r => s); (t & ~u)`
  - Invalid (biconditional): `p <=> q`
  - Invalid (negation on a compound formula): `~(p | q)`
  - Invalid (same variable on both sides of implication): `p => p`
  - Invalid (conflicting implications): `p => q; q => p`

### Higher-Order Formula (THF) Mode Tutorial & Rules

The THF (Typed Higher-Order Form) mode allows you to generate theorems using higher-order logic. The THF mode in this program is explicitly limited to standard Henkin semantics.

**1. Declare Base Types**
Before writing higher-order formulas, you must declare the base types you intend to use. Use `$tType` to define them.
- For example, to define a type named `int`: `int: $tType;`

**2. Declare Constants and Functions**
Declare constants or functions that belong to those types.
- Constant: `c1: int;`
- Unary function: `f1: int > int;`

**3. Declare Higher-Order Predicates**
THF mode allows predicates to take other predicates as arguments. The Boolean type is represented by `$o` in TPTP.
- First-order predicate (takes one `int`, returns boolean): `q1: int > $o;`
- Higher-order predicate (takes an `int` and a predicate `int > $o`, returns boolean): `p1: int > (int > $o) > $o;`

**4. Write Higher-Order Formulas**
After declaring the types, you can write formulas. Formulas must be existentially closed, and use `@` for function/predicate application.
- Example: `? [X: int, P: int > $o] : ((p1 @ X @ P) | (p1 @ X @ P))`

**Comprehensive Example**
You can directly copy and paste the following text into the formula input box (separated by semicolons):
```text
int: $tType;
p1: int > (int > $o) > $o;
q1: int > $o;
? [X: int, P: int > $o] : ((p1 @ X @ P) | (p1 @ X @ P));
? [Y: int, Q: int > $o] : ((p1 @ Y @ Q) & (p1 @ Y @ Q))
```

**Input Rules and Constraints**
- Multiple inputs are separated by semicolons `;`. Formulas should be written directly as THF statements in the input box, without the full `thf(...)` wrapper.
- Type declarations must be placed before the formulas that use the declared symbols. Using a symbol before declaring it will be considered invalid when exporting problems.
- Variable names should start with uppercase letters; constant, function, and predicate names should start with lowercase letters.
- All symbol applications must match their declared arities and types. For example, if `q1: int > $o`, then `((q1 @ X) @ X)` is an over-application and will be rejected.
- **Supported THF Fragment**: The current automated THF generator is intentionally restricted to an ATP-friendly second-order fragment. It automatically generates one first-order object argument and one predicate argument of type `(T > $o)`, and does not automatically generate lambda abstractions `^`.

## Validation Rules

- **General Validation Rules**
  - At least two formulas/literals must be entered.
  - No full-width characters allowed.
  - Parentheses must match.
- **Literal Mode Specific Validation Rules**
  - No Identical Predicate Symbols: *Invalid*: `p(a)` and `p(b)`; *Valid*: `p(a)` and `q(b)`.
  - No Complementary Predicate Symbols: *Invalid*: `p(a)` and `~p(a)`; *Valid*: `p(a)` and `~q(b)`.
  - Function Arity Consistency: *Invalid*: `f(a)` and `f(a, b)`; *Valid*: `f(a)` and `g(a, b)`.
- **Formula Mode Specific Validation Rules**
  - Variables must be properly bound: *Invalid*: `p(X) & q(Y)` (if `X`, `Y` are not bound by quantifiers); *Valid*: `![X,Y]: (p(X) & q(Y))`.
  - Parentheses Matching: *Invalid*: `![X]: p(X`; *Valid*: `![X]: p(X)`.
  - Correct Quantifier Syntax: *Invalid*: `!X: p(X)`; *Valid*: `![X]: p(X)`.
  - No Complementary Sub-formulas: *Invalid*: `(Formulas_1 | ~Formulas_1) & ~Formulas_1`; *Valid*: `(Formulas_1 | ~Formulas_2) & ~Formulas_3`.
  - **FOF Constraint Validation**
    - Reject any input containing `<=>`.
    - Reject any input containing `true` or `false`.
    - Reject any input where a negation `~` appears outside the antecedent of an implication or modifies a non-atomic formula.
    - Reject any input where the left and right sides of an implication `=>` are identical atomic formulas.
- **Propositional Mode Specific Validation Rules**
  - Propositional variables must be used consistently as propositional symbols rather than as predicate terms.
  - Negation may only apply directly to a propositional variable: *Invalid*: `~(p | q)`; *Valid*: `~p`.
  - Conjunction and disjunction may only connect propositional variables or their negations.
  - Implication must connect two different propositional variables, and only the antecedent may be negated.
  - Different propositional formulas in one input set must not share propositional variable symbols.
  - If the input set consists of literals, identical literals and complementary literals are rejected.
- **THF Mode Specific Validation Rules**
  - THF mode is restricted to the standard Henkin-semantics setting used by the current implementation.
  - Type declarations are separated from formulas and are not treated as theorem-generating formulas themselves.
  - Duplicate type declarations for the same symbol are rejected.
  - Applications must respect declared symbol arity: *Invalid*: `p: int > $o` together with `((p @ X) @ Y)`; *Valid*: `(p @ X)`.
  - Exported THF declarations are emitted before generated clauses so that external provers can read symbol declarations before use.

## How to Use

- **Switching Input Modes**
  1. In the "Generator" tab, find the Logic Type tabs at the top (Propositional, First-Order, Higher-Order).
  2. Click the desired logic type, then select the corresponding mode (Literal, Formula) from the radio buttons below.
  3. The input area, prompt text, and generation buttons will update accordingly.

- **Using First-Order / Higher-Order Literal Mode**
  1. Select the First-Order or Higher-Order tab, then select Literal.
  2. Enter multiple literals separated by semicolons, for example: `p(a); ~q(b); r(f(X)); s(g(Y), Z)`.
  3. The program automatically parses and validates all inputs, displaying detailed error messages if validation fails.

- **Using First-Order Formula Mode**
  1. Select the First-Order tab, then select Formula.
  2. Enter multiple formulas separated by semicolons, for example: `p(X);![Y]: q(Y) => r(Y);?[Z]: s(Z) | t(Z)`.
  3. The program automatically parses and validates all inputs, including the FOF constraints, displaying detailed error messages if validation fails.

- **Using Propositional Mode**
  1. Select the Propositional tab.
  2. Select Literal to input propositional literals (e.g., `p; ~q`), or select Formula to input propositional formulas (e.g., `(r | ~s); (~t => u)`).
  3. The program automatically parses and validates all inputs according to the current propositional-mode constraints.

- **Using THF Formula Mode**
  1. Select the Higher-Order tab, then select Formula (THF).
  2. Enter type declarations and THF formulas separated by semicolons.
  3. Use this mode only for THF input intended under standard Henkin semantics.
  4. Place the necessary type declarations before the formulas that use those symbols.
  5. The program automatically validates declaration structure, existential closure, and application arity before theorem generation.

- **Automated Input Generation**
  - **First-Order / Higher-Order Literals:** In the First-Order or Higher-Order Literal mode, click "Automated Literals Generator". Select the number to generate (2-1000). The program automatically fills the input area with random predicates, variables, constants, and negations.
  - **First-Order Formulas:** In the First-Order Formula mode, click "Automated Formulas Generator". Select the number to generate. The program automatically fills the input area with random atomic or quantified FOF formulas passing all validation rules.
  - **Propositional Literals:** In the Propositional Literal mode, click "Automated Propositional Literals Generator". The program automatically generates propositional literal inputs.
  - **Propositional Formulas:** In the Propositional Formula mode, click "Automated Propositional Generator". The program automatically generates propositional formulas that satisfy the propositional constraints.
  - **THF Formulas:** In the Higher-Order Formula mode, click "THF Formulas Generator". The program automatically generates type declarations and ATP-friendly second-order THF formulas.
- **Generating Theorems**
  1. Ensure all inputs are valid.
  2. Click "Theorem Generator".
  3. The program will automatically generate `N!` (factorial) theorems based on `N` input literals or formulas.
  4. Browse the results using paging controls.
- **Exporting Theorems**
  1. After successfully generating theorems, click the "Export" button.
  2. In the dialog box that appears:
     - Select export range: all pages, page range, or selected pages.
     - Select file naming method: default naming or custom prefix.
     - Select export directory.
  3. Click export to complete the batch export.
- **Paging and Navigation**
  - Located at the bottom of the interface:
    - Total Pages Display: Shows "Theorem Total: X" (displays "N/A" when input > 10 literals/formulas).
    - Page Number Box: Displays the current page number; users can enter a number to jump.
    - Buttons: `<<` Previous page, `>>` Next page.

## FAQ

- **Q: Should I use literal mode or formula mode?**
  - A: It depends on your needs:
    - If you need to input simple predicates and literals, use literal mode.
    - If you need to use complex logical structures such as quantifiers and logical connectives (excluding `<=>`), use formula mode.
    - If you need purely propositional literals or propositional formulas, use propositional mode.
    - If you need typed higher-order input in TPTP THF syntax, use THF mode.
- **Q: What can Propositional Mode generate?**
  - A: Propositional Mode can generate theorems in propositional logical form. It supports propositional literals and restricted propositional formulas, and uses the current propositional-mode validation rules to keep generated inputs well-formed.
- **Q: How should I understand literal-mode theorems logically?**
  - A: Literal-mode theorems can be read in a first-order sense in standard use, but the same notation can also be interpreted in a second-order or higher-order setting when required by the surrounding theory. For this reason, the program keeps one shared symbolic notation for literal input rather than separating first-order and second-order literal alphabets. The program does not impose a dedicated semantics restriction on literal-mode input itself.
- **Q: What semantics does THF mode assume?**
  - A: In the current implementation, THF mode is intended only for input under standard Henkin semantics. The corresponding THF validation and generation rules are documented with that restriction in mind.
- **Q: What kind of higher-order formulas does THF mode currently generate automatically?**
  - A: The current automated THF generator is intentionally conservative. It generates typed second-order formulas with first-order object arguments and one predicate argument of type `(T > $o)`, avoids lambda abstraction, avoids function-type arguments such as `(int > int)`, and limits each generated formula to at most one conjunction or disjunction. This restriction is designed to improve compatibility with automated theorem provers.
- **Q: In formula mode, how do I correctly represent negation?**
  - A: In formula mode, the negation operator `~` is restricted. It can only be used to modify an atomic formula and only within the antecedent of an implication. For example, `~p(X) => q(Y)` is correct. Using `~` on the consequent (`p(X) => ~q(Y)`) or on a complex formula is not allowed.
- **Q: No theorems are generated from my input. What should I do?**
  - A:
    1. Check if the syntax is correct (parentheses, commas).
    2. Ensure there are no full-width characters.
    3. Verify that predicate names start with lowercase letters.
    4. Ensure parameters are not empty and start with letters.
    5. Ensure rules are not violated (no identical predicate symbols, no complementary predicate symbols, consistent function arity).
    6. For Formula Mode, ensure you are not using prohibited symbols like `<=>`, `true`, `false`, or violating the negation/implication structure rules.
    7. Check the specific error message provided by the program, which will indicate which literal/formula and what type of error occurred.
- **Q: Can I use nested functions in formulas?**
  - A: Yes, both modes support nested functions, for example: `f(g(X), h(a, Y))`.
- **Q: How do I export all generated theorems?**
  - A: Click the "Export" button, select "Export all pages" in the dialog box that appears, then select the export directory and file naming method, and click export.


## Modal Logic Support

When `"enable_modal_logic": true` is configured in `app_config.json`, the system enables support for Modal Logic. The default logic options in the UI are replaced with their modal equivalents:

*   **Modal Propositional Logic**
    *   **Literal**: Enter modal propositional literals separated by semicolons. Example: `[]p; <>q; ~[]r; ~<>s`
    *   **Formula**: Enter modal propositional formulas. Example: `([]p & <>q) => ~[]r`
*   **Modal First-Order Logic**
    *   **Literal**: Enter modal literals containing variables and constants. Example: `[]p(X); ~<>q(f(Y))`
    *   **Formula**: Enter modal formulas with quantifiers. Example: `![X]: ([]p(X) => <>q(X))`
*   **Modal Higher-Order Logic (THF)**
    *   **Literal**: Higher-order literals using the shared notation. Example: `[]p(a); ~<>q(f(X))`
    *   **Formula**: Modal inputs featuring higher-order type declarations and functions.

**Notes**:
*   The necessity operator is represented by `[]` (Box), and the possibility operator by `<>` (Diamond).
*   Modal operators can be immediately preceded by the negation symbol `~`, e.g., `~[]p` and `~<>p`.
*   All generated TPTP file outputs will preserve the `[]` and `<>` notation for modal logic.

### Launching & Distributing Modal Logic Version

1. **Direct Launch & Testing**
   * Edit `app_config.json` in the root directory and ensure `"enable_modal_logic": true` is included.
   * Run the application:
     ```bash
     python -m app.main
     ```
   * The application UI will automatically switch to modal logic tabs (Modal Propositional, Modal First-Order, Modal Higher-Order).

2. **Packaging & Distribution**
   * When packaging using the build script, add the `--modal` flag. For example, to package a version using Version 2 icon (`resources/icon2.png`):
     ```bash
     python build_final_pyarmor.py --version 2 --modal
     ```
   * The build script will automatically inject `"enable_modal_logic": true` into `app_config.json` and bind the Version 2 icon into the executable.

