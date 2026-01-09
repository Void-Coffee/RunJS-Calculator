# RunJS-Calculator

let a = Number(prompt("Wpisz Liczbe a"))
let znak = prompt("Wpisz znak")
let b = Number(prompt("Wpisz Liczbe b"))

if (znak == "+")
  console.log(a + b)
else if (znak == "-")-
  console.log(a - b)
else if (znak == "*")
  console.log(a * b)
else if (znak == "/")
  if (b == 0)
    console.log("Liczba nie może być dzielona przez 0")
  else
    console.log(a / b)

