# Informe

## Casos de prueba y valores de prueba.

Todas las decisiones que se han tomado para la selección de casos y valores de prueba son las del trabajo teórico, en todas las estrategias seguidas.

## Realización del testing.

Se nos entregó un problema para comprobar qué tipo de triángulo es un objeto al que le metemos por parámetro lados y ángulos. Para ver el antes y el después:

**Problema entregado**

```
package ejercicioISO;

import java.util.*;

public class Triangulo {
	
	public static Scanner sc = new Scanner(System.in);
	
	private double lado1, lado2, lado3, angulo1, angulo2, angulo3;
	
	public Triangulo() {
		this.lado1 = this.pedirDato();
		this.lado2 = this.pedirDato();
		this.lado3 = this.pedirDato();
		this.angulo1 = this.pedirDato();
		this.angulo2 = this.pedirDato();
		this.angulo3 = this.pedirDato();
	}
	
	public double pedirDato() {
		double dato = 0.0;
		try {
			System.out.print("Inserta dato ");
			dato = sc.nextDouble();
			if(dato <= 0)
				throw new IllegalArgumentException();
		} catch(InputMismatchException ime) {
			System.out.println("Error: Los datos no pueden ser letras");
			System.exit(1);
		} catch(IllegalArgumentException iae) {
			System.out.println("Error: Los datos no pueden ser menor o igual que cero");
			System.exit(1);
		}
		
		return dato;
	}
	
	public void tipoTriangulo() {
		boolean es_equilatero = false;
		
		if((this.angulo1 + this.angulo2 + this.angulo3) != 180) 
			System.out.println("No es un triángulo");
		else if(this.lado1>=(this.lado2+this.lado3) || this.lado3>=(this.lado2+this.lado1) || 
				this.lado2>=(this.lado1+this.lado3))
			System.out.println("No es un triángulo");
		else {
			if(this.lado1 == this.lado2 && this.lado2 == this.lado3) {
				es_equilatero = true;
				System.out.println("Triángulo equilatero");
			}
			else if(this.lado1==this.lado2 || this.lado3==this.lado1 || this.lado3==this.lado2) 
				System.out.println("Triángulo isósceles");
			else if(this.lado1!=this.lado2 && this.lado2!=this.lado3 && this.lado3!=this.lado1)
				System.out.println("Triángulo escaleno");
			
			if(this.angulo1 < 90 && this.angulo2 < 90 && this.angulo3 < 90)
				System.out.println("Triángulo acutángulo");
			else if((this.angulo1 == 90 || this.angulo2 == 90 || this.angulo3 == 90) && !es_equilatero)
				System.out.println("Triángulo rectángulo");
			else if((this.angulo1 > 90 || this.angulo2 > 90 || this.angulo3 > 90) && !es_equilatero)
				System.out.println("Triángulo obtusángulo");
		}
	}	
}
```

**Problema arreglado durante la realización testing**

```
package BC03.P2;


public class Triangulo {


	@SuppressWarnings("serial")
	class ErrorException extends Exception{
        public ErrorException(String msg){
            super(msg);
        }
	}
	public Triangulo(double lado1, double lado2, double lado3, double angulo1, double angulo2, double angulo3) throws ErrorException {
		this.setLado1(lado1);
		this.setLado2(lado2);
		this.setLado3(lado3);
		this.setAngulo1(angulo1);
		this.setAngulo2(angulo2);
		this.setAngulo3(angulo3);

	}



	public void setLado1(double lado1) throws ErrorException {
		if (lado1 > 0) {
			this.lado1 = lado1;
		}  else {
			throw new ErrorException("Lado no válido");
		}
		
	}


	public void setLado2(double lado2)throws ErrorException {
		if (lado2 > 0) {
			this.lado2 = lado2;
		}  else {
			throw new ErrorException("Lado no válido");
		}
	}



	public void setLado3(double lado3) throws ErrorException {
		if (lado3 > 0) {
			this.lado3 = lado3;
		}  else {
			throw new ErrorException("Lado no válido");
		}
	}



	public void setAngulo1(double angulo1) throws ErrorException {
		if (angulo1 > 0) {
		this.angulo1 = angulo1;
		} else {
			throw new ErrorException("Ángulo no válido");
		}
	}


	public void setAngulo2(double angulo2) throws ErrorException{
		if (angulo2 > 0) {
			this.angulo2 = angulo2;
			} else {
				throw new ErrorException("Ángulo no válido");
			}
	}



	public void setAngulo3(double angulo3) throws ErrorException{
		if (angulo3 > 0) {
			this.angulo3 = angulo3;
			} else {
				throw new ErrorException("Ángulo no válido");
			}
	}

	private double lado1, lado2, lado3, angulo1, angulo2, angulo3;

	public String tipoTriangulo() {
		String tipoTriangulo = "";
		boolean esEquilatero = false;
		if ((this.angulo1 + this.angulo2 + this.angulo3) != 180)
			 tipoTriangulo = "No es un triángulo";
		else if (this.lado1 >= (this.lado2 + this.lado3) || this.lado3 >= (this.lado2 + this.lado1)
				|| this.lado2 >= (this.lado1 + this.lado3))
			 tipoTriangulo = "No es un triángulo";
		else if ((this.angulo1 == this.angulo2 && this.angulo1 == this.angulo3)
				&& (this.lado1 != this.lado2 || this.lado1 != this.lado3))
			 tipoTriangulo = "No es un triángulo";
		else if ((this.angulo1 != this.angulo2 || this.angulo1 != this.angulo3)
				&& (this.lado1 == this.lado2 && this.lado1 == this.lado3))
			 tipoTriangulo = "No es un triángulo";
		
		else {
			if (this.lado1 == this.lado2 && this.lado2 == this.lado3) {
					
				esEquilatero = true;
				tipoTriangulo = "Triángulo equilatero y acutángulo";
			} else if (this.lado1 == this.lado2 || this.lado3 == this.lado1 || this.lado3 == this.lado2)
				tipoTriangulo = "Isosceles";
	
				
			else if (this.lado1 != this.lado2 && this.lado2 != this.lado3 && this.lado3 != this.lado1)
				tipoTriangulo ="Escaleno";

			if ((this.angulo1 < 90 && this.angulo2 < 90 && this.angulo3 < 90) && !esEquilatero)
				tipoTriangulo+=" Acutangulo";
			else if ((this.angulo1 == 90 || this.angulo2 == 90 || this.angulo3 == 90))
				tipoTriangulo +=" Rectangulo";
			else if ((this.angulo1 > 90 || this.angulo2 > 90 || this.angulo3 > 90))
				tipoTriangulo += " Obtusangulo";
		}
		return tipoTriangulo;
	}
}
```

Esto es debido a que mientras realizamos las diversas pruebas nos dimos cuenta de lo difícil que era probar el programa conforme nos había sido entregado y tuvimos que realizar modificaciones probarlo de manera correcta.

## Reports, tests y coberturas

Ahora vamos a comentar ciertas imágenes generadas por los distintos plugins usados:

![image](https://user-images.githubusercontent.com/109770731/208492347-b51e5703-b797-471c-a108-c385c8f330fd.png)

Aquí podemos observar que se han realizado 31 tests diferentes y que todos han sido satisfactorios. En nuestro caso, realizamos los tests separando por secciones (each use, pair wise, cobertura de decisiones y MC/DC)

En cuanto a la cobertura:

![image](https://user-images.githubusercontent.com/109770731/208492730-2a3178f2-91e2-46ec-9951-cb47605174dd.png)

Podemos apreciar que en la clase Triángulo, donde se encontraba el método que debíamos probar, obtenemos una cobertura del 96 por ciento.
El Main no debe ser tenido en cuenta.

