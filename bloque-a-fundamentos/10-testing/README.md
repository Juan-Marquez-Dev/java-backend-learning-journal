# Testing: JUnit 5 — Fundamentos

## Por qué testear

Un test no es código extra — es la forma de documentar y verificar automáticamente que una clase se comporta como se espera, y de detectar si algo se rompe sin darse cuenta. Es la red de seguridad que reemplaza el "creo que funciona" por "tengo evidencia de que funciona".

## Anotaciones básicas

**`@Test`**: marca un método como un caso de prueba ejecutable por JUnit. Sin esta anotación, JUnit ignora el método por completo — es solo una convención de nombres, no magia; JUnit literalmente busca esta etiqueta para saber qué ejecutar.

**`@BeforeEach`**: marca un método que se ejecuta automáticamente antes de **cada** test individual. Útil para preparar datos comunes sin duplicar código, sin sacrificar independencia entre tests.

```java
private Account account;

@BeforeEach
void setUp() {
    account = new Account("1234567890", new BigDecimal("500.00"));
}

@Test
void shouldReturnTheAccountNumberItWasCreatedWith() {
    assertEquals("1234567890", account.getAccountNumber());
}
```

## Assertions

`assertEquals(esperado, real)` afirma que dos valores deben ser iguales. Si no lo son, el test falla y JUnit reporta ambos valores para diagnóstico rápido. Convención: primer parámetro el valor esperado, segundo el valor real obtenido del código bajo prueba.

## Principio clave: independencia de tests

Cada test debe poder ejecutarse solo, sin depender de otro test ni compartir estado mutable con otro test. JUnit no garantiza el orden de ejecución de los tests dentro de una clase.

**Por qué importa:** si dos tests comparten un objeto mutable, el resultado de uno puede depender de si otro test corrió antes y lo modificó — esto produce "tests fantasma" que a veces pasan y a veces fallan sin que el código haya cambiado. La solución no es evitar preparar datos comunes, sino usar `@BeforeEach`: JUnit crea una instancia nueva de la clase de test por cada método `@Test`, así que aunque el código de `setUp()` se vea compartido, cada test recibe un objeto fresco e independiente.

## Nombrado descriptivo de tests

Cada método de test prueba una sola cosa, con un nombre que describe el comportamiento esperado (`shouldReturnTheBalanceItWasCreatedWith`), no una implementación técnica. Si falla, el nombre del método ya comunica qué se rompió, sin necesidad de leer el código del test.

## Código de referencia

Ver [`legacy-bridge/app/src/test/java/com/juanmarquez/legacybridge/AccountTest.java`](https://github.com/Juan-Marquez-Dev/legacy-bridge/blob/main/app/src/test/java/com/juanmarquez/legacybridge/AccountTest.java)
