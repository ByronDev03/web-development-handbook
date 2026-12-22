<h1 align="center">ESTADOS EN REACT</h1>

<p align="center">
El estado (state) permite que tus componentes sean dinámicos e interactivos. Cuando el estado cambia, React vuelve a renderizar el componente y la UI se actualiza automáticamente.
</p>

---

## ¿Qué es el estado?

Es un objeto que contiene datos que pueden cambiar con el tiempo. Los componentes usan el estado para guardar información que afecta lo que se muestra en la pantalla.

---

## ¿Para qué sirve?

- Manejar datos que cambian en el tiempo.
- Responder a eventos del usuario.
- Controlar formularios, modales, menús, etc.
- Crear interfaces dinámicas e interactivas.

---

## ¿Cómo funciona?

<div align="center">
  <img src="/imgs/react1.avif" width="600" alt="¿Cómo funciona?" />
</div>

---

## Reglas importantes

- El estado es privado del componente que lo declara.
- Actualizar el estado es asíncrono.
- No modifiques el estado directamente.
- Usa siempre la función que actualiza el estado.

> [!IMPORTANT]
> **Nunca hagas:** `estado = nuevoValor;`
> **Siempre usa:** `setEstado(nuevoValor);`

---

## ¿Cómo usar estado?

1. Importa `useState`
`import { useState } from 'react';`

2. Declara una variable de estado
`const [estado, setEstado] = useState(valorInicial);`

- **estado:** es el valor actual.
- **setEstado:** función para actualizar el valor.
- **valorInicial:** valor con el que inicia el estado.

> [!NOTE]
> Se puede tener múltiples estados en un componente.

---

## Ejemplo básico

El siguiente ejemplo representa un contador con botones para incrementar y disminuir su valor.

```javascript
import { useState } from 'react';

function Contador() {
  const [conteo, setConteo] = useState(0);

  return (
    <div style={{ textAlign: 'center' }}>
      <h2>Contador: {conteo}</h2>
      <button onClick={() => setConteo(conteo + 1)}>+1</button>
      <button onClick={() => setConteo(conteo - 1)}>-1</button>
    </div>
  );
}
```

**Resultado final:**

<div align="center">
  <img src="/imgs/react2.avif" width="600" alt="Ejemplo contador"/>
</div>

---

## Ejemplos de uso del estado

1. **Toggle (mostrar/ocultar)**

```javascript
const [activo, setActivo] = useState(true);
setActivo(!activo);
```

2. **Formulario controlado**

```javascript
const [nombre, setNombre] = useState('');
onChange={(e) => setNombre(e.target.value)}
```

3. **Lista dinámica**

```javascript
const [items, setItems] = useState([]);
setItems([...items, nuevoItem]);
```

4. **Cargando datos**

```javascript
const [cargando, setCargando] = useState(false);
const [datos, setDatos] = useState(null);
```

---

## Tipos de estado

1. **Estado primitivo**

```javascript
string, number, boolean, null, undefined.
const [edad, setEdad] = useState(25);
```

2. **Estado complejo** Objetos, arrays, combinaciones.

```javascript
const [usuario, setUsuario] = useState({
  nombre: 'Ana',
  edad: 28
});
```

---

## Actualizar estado

- Puedes pasar un nuevo valor directamente:
  `setConteo(10);`

- O pasar una función que recibe el valor anterior (útil cuando el nuevo estado depende del anterior):
  `setConteo(prev => prev + 1);`

  prev es el valor anterior del estado.

---

## Actualizaciones asíncronas

Las actualizaciones de estado son asíncronas. No confíes en el valor inmediatamente después de actualizarlo.

```javascript
setConteo(conteo + 1);
console.log(conteo); // Puede mostrar el valor anterior
```

Si necesitas ejecutar algo después de que el estado cambió, usa `useEffect`.

```javascript
useEffect(() => {
  console.log('El estado cambió:', conteo);
}, [conteo]);
```

---

## No mutar el estado

No modifiques objetos o arrays directamente. Crea una copia y actualiza la copia.
- ❌ **Mal**

```javascript
usuario.nombre = 'Luis';
setUsuario(usuario);
```

- ✅ **Bien**

```javascript
setUsuario({ ...usuario, nombre: 'Luis' });
setItems([...items, nuevoItem]);
```

---

## Estado vs Props		

|                       | Estado (State)                  | Props                                             | 
| :---:                 | :---:                           | :---:                                             |
| Quién lo controla     | El propio componente            | El componente padre                               | 
| Cambian con el tiempo | Sí                              | Solo si el padre re-renderiza y pasa nuevas props |
| Mutables              | Sí, con setState                | No, son de solo lectura                           |
| Ejemplo               | `const [x, setX] = useState(0)` | `<Hijo nombre={nombre} />`                        |

---

## ¿Dónde debe vivir el estado?
Colocar el estado en el componente común más cercano que necesite usar o modificar ese dato.

<div align="center">
  <img src="/imgs/react3.avif" width="600" alt="¿Dónde debe vivir el estado?"/>
</div>

---

## En resumen

- El estado hace que tu UI sea dinámica e interactiva.
- Decláralo con useState.
- Actualízalo con su función de actualización.
- No lo mutés directamente.
- Colócalo en el lugar correcto.
- Úsarlo con sabiduría Un buen manejo de estado hace mejores aplicaciones.
