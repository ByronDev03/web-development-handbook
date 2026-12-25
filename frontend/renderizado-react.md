<h1 align="center">RENDERIZADO EN REACT</h1>

<p align="center">
React es una biblioteca declarativa: describe cómo debe verse la UI y React se encarga de actualizar el DOM de la forma más eficiente posible.
</p>

## ¿Qué es el renderizado?

Es el proceso mediante el cual React convierte tus componentes y datos en elementos del DOM que el usuario ve en pantalla.

## Idea clave

- Cuando el estado o las props cambian, React vuelve a ejecutar el componente.
- React crea un nuevo árbol de elementos (virtual DOM).
- Compara el árbol nuevo con el anterior (Diffing).
- Actualiza solo lo necesario en el DOM (rápido y eficiente).

## ¿Cómo funciona?

<div align="center">
  <img src="/imgs/react4.avif" width="600" alt="¿Cómo funciona?" />
</div>

## Virtual DOM

React no manipula el DOM directamente. Trabaja con una representación en memoria (virtual DOM) para decidir qué cambiar.

<div align="center">
  <img src="/imgs/react5.avif" width="600" alt="Virtual DOM" />
</div>

*Solo actualiza lo que realmente cambió.*

## Ejemplo visual del Diffing

<div align="center">
  <img src="/imgs/react5.avif" width="600" alt="Ejemplo visual del Diffing" />
</div>

*React detecta que solo cambió el texto de `<p>`. Actualiza únicamente ese nodo en el DOM.*

## ¿Cuándo React vuelve a renderizar?

- Cuando cambia el estado (useState, useReducer).
- Cuando cambian las props del componente padre.
- Cuando cambia el contexto (useContext).
- Cuando se fuerza con una actualización manual.

**Ejemplo con useState**

```jsx
function Contador() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Contador: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}
```

## Fases del renderizado (Render Cycle)

**1. Render (fase de renderizado):** React ejecuta el componente y calcula qué debe mostrarse.

- No toca el DOM en esta fase.

**2. Commit (fase de confirmación):** React aplica los cambios al DOM.

**3. Efectos (useEffect):** Después del commit, se ejecutan los efectos secundarios.

## Tipos de renderizado

1. **Renderizado inicial (mount):** Ocurre cuando el componente se muestra por primera vez.

2. **Renderizado de actualización (update):** Ocurre cuando cambian estado o props y el componente se vuelve a renderizar.

> [!NOTE]
> En ambos casos, React busca hacer el mínimo trabajo posible.

## Optimización del renderizado

1. **React.memo:** Evita re-renderizar componentes si sus props no cambiaron.

```jsx
const Item = React.memo(function Item({ data }) {
  return <li>{data.name}</li>;
});
```

2. **useCallback / useMemo:** Evitan recrear funciones u objetos en cada render.

```jsx
const handleClick = useCallback(() => {
  // lógica
}, [dependency]);
```

3. **Dividir componentes:** Componentes más pequeños = renders más focalizados.

## ¿Qué NO causa re-render?

- Cambios en variables normales (let/const) que no estén en estado o props.
- Mutar objetos/arrays sin cambiar su referencia.
- Actualizaciones de estado con el mismo valor.

**Ejemplo: mismo valor, no re-render**

```jsx
const [count, setCount] = useState(1);

setCount(1);             // React ignora, no cambia
setCount(prev => prev);  // No re-render
```

> [!NOTE]
> React compara por referencia (===) en muchos casos para decidir si renderizar.

## Modo estricto (Strict Mode)

En desarrollo, React.StrictMode puede renderizar dos veces para detectar posibles problemas.

**Flujo ilustrado:**

```text
Render 1
   ↓
Render 2 (descartado)
   ↓
Render real
```

No afecta la producción, es solo para ayudarte a detectar efectos secundarios no deseados.

## Resumen en 1 diagrama

```text
Cambio de estado o props
          ↓
        Render
      (virtual DOM)
          ↓
       Diffing
    (comparación)
          ↓
        Commit
    (aplica cambios)
          ↓
     DOM actualizado
          ↓
     El ciclo se repite
```

## Buenas prácticas

- Mantén el estado lo más local posible.
- Evita cálculos pesados dentro del render.
- Usa claves (`key`) en listas.
- Memoriza cuando sea necesario, no por defecto.
- Perfila tu app (React DevTools Profiler).

## En resumen

React renderiza tus componentes como funciones de tu estado y props. Luego actualiza el DOM de la forma más eficiente posible.

**MENOS TRABAJO PARA EL DOM, MEJOR RENDIMIENTO PARA TU APP.**

`</>` Entender el renderizado te ayuda a escribir apps más rápidas, predecibles y fáciles de mantener. `</>`
