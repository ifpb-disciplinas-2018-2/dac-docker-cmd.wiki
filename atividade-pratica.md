# Atividade Prática

Desenvolva uma _image_ do Docker em que seja possível:

* Copiar os arquivos `Principal.java` e `Conta.java` para o diretório padrão;
* Compilar as classes `Principal` e `Conta`;
* Gerar um arquivo `exemplo.jar` contendo as classes compiladas;
* Executar o arquivo `exemplo.jar`;

O Objetivo é que no momento em que o _container_ seja iniciado o arquivo `exemplo.jar` seja executado.

```
package ifpb.dac.main;
public class Principal {
    public static void main(String[] args) {
        Conta conta = new Conta();
        conta.depositar(12d);
    }
}
```

```
package ifpb.dac.account;
public class Conta {
    public void depositar(double d) {
        System.out.println("Depósito confirmado!");
    }
}
```
