# POO: Encapsulación e Inmutabilidad

## Contexto

Primera clase de dominio del proyecto `legacy-bridge`: `Account`, una representación simple pero deliberadamente diseñada de una cuenta bancaria.

## Conceptos aplicados

### 1. Tipo correcto para dinero: `BigDecimal`, nunca `double`/`float`

Los tipos de punto flotante (`double`, `float`) representan decimales en binario y acumulan errores de redondeo microscópicos (ej: `0.1 + 0.2` puede no dar exactamente `0.3`). En sistemas financieros esto es inaceptable — un error de redondeo multiplicado por millones de transacciones es dinero real mal calculado, auditable y potencialmente ilegal. `BigDecimal` representa los números con precisión exacta.

```java
private final BigDecimal balance; // correcto
private final double balance;     // nunca, para dinero
```

### 2. Encapsulación

Los campos son `private` — nada fuera de la clase puede leerlos o modificarlos directamente. El único acceso permitido es a través de métodos públicos controlados (los getters). Esto protege la integridad del objeto: la clase decide cómo se accede a sus datos, no el código externo.

```java
private final String accountNumber;
private final BigDecimal balance;

public String getAccountNumber() { return accountNumber; }
public BigDecimal getBalance() { return balance; }
```

### 3. Inmutabilidad

Los campos son `final`: se asignan una única vez, en el constructor, y nunca pueden cambiar después. Deliberadamente **no existen setters**.

**Por qué importa:** si necesitas "cambiar" el saldo de una cuenta, no modificas el objeto existente — creas una representación nueva o registras una transacción (patrón que se explora más adelante). Ventajas concretas:
- Previene una categoría entera de bugs de concurrencia: un objeto inmutable no puede ser corrompido por dos hilos escribiendo a la vez, porque nadie puede escribir después de creado.
- Hace el código más fácil de razonar: si tienes una referencia a un `Account`, sabes que sus valores no van a cambiar "por debajo" mientras lo usas.

```java
public Account(String accountNumber, BigDecimal balance) {
    this.accountNumber = accountNumber;
    this.balance = balance;
}
// Sin setAccountNumber() ni setBalance() — no existen a propósito
```

## Nota sobre Java moderno: `record`

Este patrón (campos `private final` + constructor + getters, sin lógica adicional) es tan común que Java 16+ ofrece una sintaxis abreviada:

```java
public record Account(String accountNumber, BigDecimal balance) {}
```

Esa línea genera automáticamente constructor, getters (sin prefijo `get`), `equals()`, `hashCode()` y `toString()`. Se eligió la forma explícita primero, a propósito, para entender qué hace cada pieza antes de usar el atajo. Regla práctica: usar `record` cuando el objeto es puramente datos inmutables sin comportamiento adicional; usar clase clásica cuando se necesita validación en el constructor, herencia, o lógica de negocio no trivial.

## Código de referencia

Ver implementación completa en [`legacy-bridge/app/src/main/java/com/juanmarquez/legacybridge/Account.java`](https://github.com/Juan-Marquez-Dev/legacy-bridge/blob/main/app/src/main/java/com/juanmarquez/legacybridge/Account.java)
