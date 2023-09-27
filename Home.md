O código começa com o fun olaMundo

Fun significa função, toda vez que colocamos fun e um nome em seguida atribuímos função ao nome ex:

fun nome

Println é um código para exibir texto, então se escrevermos println ("Ola pessoas") será exibido na tela "Ola pessoas"
Então o inicio do código ficará

fun olaMundo() {
  println("olamundo")
}


Do lado da função entre () podemos colocar colocar uma variavel e o tipo dela exemplo:
fun bemV(nome: String) {
  println("bem vindo " + nome)
}
Do lado do "bem vindo" foi adicionado + e a variavel que é nome
Variável do tipo string é para texto.


aqui foi adicionado uma variável do tipo Int, para numeros inteiros
fun idade(nome: String, idade: Int) {
  println(nome + "tem" + idade + "anos")
}



Essa função é de soma somando 2 numeros inteiros
fun soma(Num1: Int, Num2: Int) {
  println(Num1 + Num2)
}

Nessa função foi adicionado return aonde retorna a função e um valor que nesse caso foi 5 
fun Coisa(x: Int): Int {
  return (x + 5)
}

fun soma2(x: Int, y: Int): Int {
  return (x + y)
}

Aqui as variáveis são do tipo Double ex: 2.0,3.0,5.5...
essa função serve para dividir o x pelo o y
fun divide(x: Double, y: Double): Double {
  return (x / y)
}
Nessa função ira ser exibido olaMundo na tela sendo repetido 3 vezes
fun main() {
  olaMundo()
  olaMundo()
  olaMundo()

O resto do código é o resultado das funções tendo os numeros que é pra somar da função bemV entre outras
  bemV("canetas")
  idade("Canetas", 17)
  soma(18, 19)
  var resultado = Coisa(40)
  println(resultado)

  var result = soma2(20, 30)
  println(result)

  var resulta = divide(6.0, 2.0)
  println(resulta)
}