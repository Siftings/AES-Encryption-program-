# AES File Encryptor
Universidad de Los Andes  
Ciberseguridad (ISIS 3311)  
Autor: Juan David Daza Caro

## Descripción

Programa en Python que cifra y descifra archivos con **AES-256-CBC**. Por medio de una clave simetrica, con el fin de proteger el contenido de los archivos.


## Requisitos

- Python 3.8 o superior
- Librería `pycryptodome`

## Instalación

```bash
# 1. Crear entorno virtual
python3 -m venv venv
source venv/bin/activate        # En macOS/Linux

# 2. Instalar dependencias
pyton3 -m pip install PyCryptodome
```

## Uso

```bash
python aes_file_encryptor.py
```

El programa muestra un menu con 3 opciones:

| Opción | Descripción |
|-|-|
|**1**|Cifrar un archivo|
|**2**|Descifrar un archivo|
|**3**|Salir|


## Estructura del archivo cifrado (.enc)

```
┌─────────────┬─────────────┬──────────────────────────┐
│  Salt (16B) │   IV (16B)  │   Datos cifrados (N B)   │
└─────────────┴─────────────┴──────────────────────────┘
```

- **Salt**: Se usa para derivar la clave AES a partir de la contraseña (PBKDF2).
- **IV**: Vector de inicialización necesario para el modo CBC.
- **Datos cifrados**: Contenido del archivo cifrado con AES-256-CBC.

## Detalles técnicos

| Parámetro | Valor |
|-----------|-------|
| Algoritmo | AES-256 |
| Modo de operación | CBC (Cipher Block Chaining) |
| Tamaño de clave | 256 bits (32 bytes) |
| Derivación de clave | PBKDF2-HMAC-SHA256, 100,000 iteraciones |
| Padding | PKCS7 |
| Salt | 16 bytes aleatorios |
| IV | 16 bytes aleatorios |
