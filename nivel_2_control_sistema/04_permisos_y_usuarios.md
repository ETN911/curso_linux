# 🔐 Permisos y usuarios

## 🧑 Usuarios
Linux es multiusuario.

```bash
whoami
id
```

## 🔑 Permisos

```text
r = leer
w = escribir
x = ejecutar
```

## 📌 Ver permisos

```bash
ls -l
```

## ⚙️ Cambiar permisos

```bash
chmod 755 archivo.sh
```

## 🧪 Ejemplo

```bash
touch script.sh
chmod +x script.sh
```

## ⚠️ sudo

Permite ejecutar como administrador:

```bash
sudo apt update
```

## 🧠 Idea clave
Linux protege todo mediante permisos estrictos.
