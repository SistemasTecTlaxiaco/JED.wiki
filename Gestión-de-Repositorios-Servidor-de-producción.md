# Gestión de Repositorios Servidor de producción

# Flujo de trabajo efectivo para desarrollo de proyectos.

## Ramas históricas. Se utilizan dos ramas para contener el histórico del proyecto. La rama master quien actúa como la rama de entregas oficiales y la rama desarrollo que sirve como rama de integración a las ramas características.

![wiki29](https://user-images.githubusercontent.com/61806280/104668414-a0a5b280-569d-11eb-839f-67f3bdcae093.png)
## Ilustración 60: Ramas históricas.

## Ramas históricas en nuestro proyecto, master rama principal y desarrollo que es la rama de integración de ramas características.

![wiki30](https://user-images.githubusercontent.com/61806280/104668373-95528700-569d-11eb-8d69-8a06a85b5b10.png)
## Ilustración 61: ramas históricas en el proyecto.

## Ramas características. Cada nueva característica debe estar integrada en una rama independiente que deriva de la rama desarrollo. Cuando la rama característica se completa está se integra a la rama desarrollo.

## Se crea la rama característica partiendo de la rama desarrollo.

![wiki31](https://user-images.githubusercontent.com/61806280/104668476-c3d06200-569d-11eb-8d44-46719ff98a81.png)
## Ilustración 62: rama característica.

![wiki32](https://user-images.githubusercontent.com/61806280/104668477-c468f880-569d-11eb-9c45-352770b12128.png)
## Ilustración 63: Rama característica.

## Ramas de entregas. Una vez la rama desarrollo ha adquirido suficientes características para catalogarla como una entrega, se crea una rama de entrega a partir de la rama desarrollo. En la rama de entrega creada se realizan correcciones menores, se anexa documentación entre otras cosas, sin anexar nuevas funcionalidades. Cuando la rama de entrega se encuentra lista se integra a la rama desarrollo y a la rama master.

![wiki33](https://user-images.githubusercontent.com/61806280/104668484-c9c64300-569d-11eb-91a2-ead824c412f0.png)
## Ilustración 64: Rama entrega partiendo de la rama desarrollo.

![wiki34](https://user-images.githubusercontent.com/61806280/104668486-c9c64300-569d-11eb-9095-34e5f194a07e.png)
## Ilustración 65: rama entrega.

## Ramas de mantenimiento. Estas ramas son usadas para corregir rápidamente una entrega en producción. Está rama se desprende de la rama master, tan pronto como el error se encuentre corregido la rama de mantenimiento es integrada en la rama master y la rama desarrollo.

![wiki35](https://user-images.githubusercontent.com/61806280/104668490-cc289d00-569d-11eb-803a-29eb9a5dcbc6.png)
## Ilustración 66: integramos a la rama master la rama mantenimiento.

![wiki36](https://user-images.githubusercontent.com/61806280/104668496-ce8af700-569d-11eb-99d5-189f4d563834.png)
## Ilustración 67: rama mantenimiento.

## Finalmente obtenemos las ramas de nuestro flujo de trabajo.

![wiki37](https://user-images.githubusercontent.com/61806280/104668498-cfbc2400-569d-11eb-8cda-cb9dad181d84.png)
## Ilustración 68: ramas del flujo de trabajo.