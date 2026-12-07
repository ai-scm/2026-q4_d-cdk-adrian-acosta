# CDK - Hola Mundo

Aplicacion de AWS CDK escrita en TypeScript. El stack `CdkStack` crea un bucket
privado de Amazon S3, aplica cifrado administrado por S3 y conexiones HTTPS, y
copia al bucket los archivos de `files/`. El nombre del bucket se muestra como
salida del stack.

## Requisitos

- Node.js y npm
- Credenciales de AWS configuradas para la cuenta donde se desplegara el stack

La region configurada para el stack es `us-east-2`. `ACCOUNT_ID` es opcional; si
se define, especifica la cuenta de destino.

## Instalacion y comandos

```bash
npm ci
npm run build
npm test
npx cdk synth
npx cdk diff
npx cdk deploy
```

Para indicar explicitamente la cuenta de destino:

```bash
ACCOUNT_ID=123456789012 npx cdk synth
ACCOUNT_ID=123456789012 npx cdk deploy
```

`npx cdk diff` compara el stack con el entorno AWS configurado y puede requerir
que el stack ya exista. El despliegue modifica recursos reales de AWS.

## Archivos del proyecto

- `bin/cdk.ts`: punto de entrada de la aplicacion CDK.
- `lib/cdk-stack.ts`: definicion de recursos del stack.
- `files/`: contenido que se publica en el bucket durante el despliegue.
- `test/`: pruebas del proyecto.

**Aviso:** el bucket tiene `RemovalPolicy.DESTROY` y `autoDeleteObjects` activos.
Al eliminar el stack, tambien se eliminan el bucket y sus objetos.
