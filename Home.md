O código começa com o fun olaMundo,

Fun significa função, toda vez que colocamos fun e um nome em seguida atribuímos função ao nome

fun olaMundo() {
  println("olamundo")
}

Println 




fun bemV(nome: String) {
  println("bem vindo " + nome)
}

fun idade(nome: String, idade: Int) {
  println(nome + "tem" + idade + "anos")
}

fun soma(Num1: Int, Num2: Int) {
  println(Num1 + Num2)
}

fun Coisa(x: Int): Int {
  return (x + 5)
}

fun soma2(x: Int, y: Int): Int {
  return (x + y)
}

fun divide(x: Double, y: Double): Double {
  return (x / y)
}

fun main() {
  olaMundo()
  olaMundo()
  olaMundo()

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