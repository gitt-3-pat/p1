# Práctica 1: Git, GitHub y Entorno de Desarrollo Java

**Autor:** Marco Díaz  
**Repositorio:** [https://github.com/Marcoodiaaz/p1](https://github.com/Marcoodiaaz/p1)

## Objetivo de la práctica
Configuración del entorno de desarrollo profesional (Java 17, Maven, IDEs) y dominio del flujo de trabajo con Git y GitHub mediante el uso de comandos por terminal.

---

## 1. Entorno de Desarrollo
Se ha procedido a la instalación y verificación del software requerido. Puedes consultar el documento completo de evidencias aquí: 📄 **[Entorno.pdf](./p1/Entorno.pdf)**

### Evidencias de instalación:
| Herramienta | Captura de Pantalla | Comando de Verificación |
| :--- | :---: | :--- |
| **Java** | ![Java](./capturas/java.png) | `java --version` |
| **Maven** | ![Maven](./capturas/maven.png) | `mvn --version` |
| **VS Code** | ![VSCode](./capturas/VisualStudio.png) | Interfaz gráfica |
| **IntelliJ** | ![IntelliJ](./capturas/IntelliJ.png) | Interfaz gráfica |

---

## 2. Gestión de Git y GitHub
Se han ejecutado los comandos fundamentales para el control de versiones. El detalle técnico y los logs de consola están disponibles en: 📄 **[git.txt](./git.txt)**

### Flujo de trabajo realizado:
1. **Clone**: Clonado del repositorio para trabajar localmente.
   ![Clone](./capturas/clone.png)
2. **Status, Add & Commit**: Gestión de cambios y creación de puntos de control.
   ![Status](./capturas/status.png)
   ![Add y Commit](./capturas/add%20y%20commit.png)
3. **Push**: Subida de la rama de trabajo al repositorio remoto.
   ![Push](./capturas/push.png)
4. **Checkout**: Creación y cambio entre ramas (`desarrollo` y `pruebas`).
   ![Checkout](./capturas/checkout.png)

---

## Elementos Adicionales (Para el 10)
- **Gestión de Ramas:** Se trabajó en la rama `desarrollo` para mantener limpia la rama `main`.
- **Resolución de Conflictos:** Se configuró el *upstream* manualmente al detectar que la rama local no tenía seguimiento en el remoto (`git push --set-upstream origin desarrollo`).
- **Estructura Organizada:** Uso de carpetas `/capturas` y archivos PDF para una documentación profesional.