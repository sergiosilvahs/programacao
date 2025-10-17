[main.py](https://github.com/user-attachments/files/22965802/main.py)
# Ex 3
'''
print ("vou pedir lhe 2 numeros")

x = int(input("Escreva o valor de x: \n"))
y = int(input("Escreva o valor de y: \n"))

res = x + y

print (f"{x} + {y} = {res}")

# Ex 4

print("Vou calcular o tempo KM/h")
x = int(input("Escreva o valor de km: \n"))
y = int(input("Escreva o tempo em minutos: \n"))

print("velocidade média em km/h: " + str(x/y*60))
print("velocidade média em m/s: " + str(x*1000) / (y*60))

#EX5



print("Forneça uma quantidade de segundos")
x = int(input("Escreva o valor de segundos: \n"))

print("segundos em dias: " )

X

#EX8

x = input("Introduza X: \n")

while True:
    if x > 1 and x < 5:
        print("Numero aceite")
        break
    else:
        print("numero incorreto")
        x = input("Introduza X: \n")



#EX9

print("Numero maior")
x = eval(input("Escreva um valor: \n"))
y = eval(input("Escreva outro valor: \n"))
z = eval(input("Escreva outro valor: \n"))

maior = max(x,y,z)

print(f"Maior numero é {maior}")

#EX10

print("Ano Bissexto: \n")
x = int(input("Introduza um numero equivalente a um ano: \n"))

if x % 4 == 0 and x % 100 != 0 or x % 400 == 0:
    print("É um ano bissexto")
else:
   print("Nao é um ano bissexto")

#ex11

print("calculador de salarios")
x = eval(input("Introduza o numero de horas trabalhadas esta semana: \n"))
y = eval(input("Introduza o seu ordenado por hora: \n"))

salario = x * y

if x < 40 :
    print("salario", salario)
else:
    horasextra = x - 40
    salarioextra = (x * y ) + (horasextra * y * 2)

    print(f"salarioextra : {salarioextra:.2f}€")

#EX12

numero_inteiro = input("Escreva um inteiro positivo: ")

numeros_impar = ""

for digitos in numero_inteiro:
    if int(digitos) % 2 == 1:
        numeros_impar += digitos

if numeros_impar == "":
    print("Não tem números impares")
else:
    print(f"Resultado: {numeros_impar}")

#EX 13

print("Invertir numeros")
x = input("Introduza um numero: \n")

invertido = x[::-1]
print("O numero invertido fica", invertido)

'''

#EX 14

numero = int(input("Introduza um numero inteiro positivo: \n"))
for 1 in range (1, 11):
    print(f+)
