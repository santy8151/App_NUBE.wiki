# Requisitos No Funcionales — Plataforma Web de Juegos en la Nube (Big‑O)

Este documento recoge los Requisitos No Funcionales (RNF) principales de la propuesta y su "peso" en notación Big‑O. Usa las variables: `u` = número de usuarios, `q` = tamaño de colas, `p` = elementos en cola de prioridad, `a` = anuncios, `N` = tamaño de la BD, `e` = eventos.

| RNF / Componente | Operación clave | Tiempo (Big‑O) | Espacio (Big‑O) | Nota / Justificación |
|---|---:|---:|---:|---|
| Tabla hash de usuarios | Búsqueda / Insert / Actualización (hash table, promedio) | **O(1)** avg → **O(u)** worst | **O(u)** | Acceso promedio constante; colisiones degeneran a O(u). Espacio proporcional a usuarios. |
| Cola FIFO (usuarios free) | Enqueue / Dequeue | **O(1)** | **O(q)** | Implementación con lista enlazada o ring buffer. |
| Cola prioridad (premium) | Insert / Extract‑max (heap) | **O(log p)** | **O(p)** | p = elementos en la cola de prioridad; heap binario típico. |
| Árbol binario anuncios (ABB no balanceado) | Buscar / Insertar / Eliminar anuncio | **O(log a)** avg → **O(a)** worst | **O(a)** | Usar árbol balanceado (AVL/Red‑Black) para O(log a) worst. |
| Selección de anuncio “más relevante” | Obtener máximo / actualizar | **O(1)** (max‑heap) / **O(log a)** (ABB reinserción) | **O(a)** | Mantener un max‑heap permite O(1) para ver máximo y O(log a) para actualizar. |
| Actualización posición anuncio | Rebalance / heapify tras view/click | **O(log a)** | — | Heapify o reinsert en árbol balanceado. |
| Asignación de tokens diarios (replenish) | Reposición para todos los usuarios | **O(u)** (batch) | — | Proceso batch; optimizable con lazy updates a O(1) amortizado por usuario. |
| Verificación / consumo de token por partida | Leer y decrementar token | **O(1)** | — | Operación atómica en DB o cache. |
| Carga del iframe (cliente → red) | Solicitar recurso + render | **O(1)** (cliente) | **O(1)** cliente | Desde perspectiva algorítmica local es O(1); latencia depende de red. |
| Autenticación (JWT / lookup) | Validar token / lookup sesión | **O(1)** avg | **O(s)** (sesiones cacheadas) | Validación JWT O(1); lookup en DB con índice O(1) promedio. |
| Rate limiting (por IP/usuario) | Comprobar + incrementar contador por request | **O(1)** | **O(r)** (contadores activos) | Implementación típica en memoria/Redis. r = claves activas. |
| Escritura de logs (observabilidad) | Append log por evento | **O(1)** amortizado | **O(L)** (logs) | Append en stream o buffer es O(1); el procesamiento en batch costará más. |
| Consultas métricas / dashboards | Query por rango temporal y métricas m | **O(m · log t)** (depende de índices) | **O(m·t)** | Depende del almacén de series temporales y del rango temporal. |
| Backup completo de BD | Dump / snapshot | **O(N)** | **O(N)** | N = tamaño de la BD. Incrementales: **O(Δ)** donde Δ = cambios. |
| Restauración desde backup | Cargar snapshot y aplicar logs | **O(N)** | **O(N)** | Restauración implica procesar todos los datos. |
| Auditoría / reconstrucción de eventos | Reproducir eventos para un rango T | **O(e)** | **O(e)** | e = número de eventos en el rango. Lineal en eventos. |
| Aplicación de políticas de priorización | Evaluar prioridad y reasignar recursos | **O(log p)** por evaluación | — | Si se usa heap/árbol para reasignación. |
| Escalado automático (auto‑scaling decision) | Calcular métricas y tomar decisión | **O(k)** | — | k = nº de métricas/instancias a evaluar; la acción de crear instancia es operativa. |
| Pruebas de carga (simulación de n usuarios) | Simulación y agregación de resultados | **O(n)** | **O(n)** | Generar n clientes virtuales escala linealmente. |
| Degradación controlada (fallback) | Comprobar disponibilidad externa y fallback | **O(1)** por request | — | Check simple + fallback; buscar alternativas puede crecer O(m). |
| Encriptación / Hashing de contraseñas (bcrypt) | Hashear / verificar | **O(cost_factor)** | **O(1)** | Cost factor configurable; costo por operación constante pero relativamente alto. |
| Tests unitarios / CI pipeline | Ejecutar suite de tests T | **O(|T| · cost_test)** | — | Tiempo proporcional al número de tests y su coste. |

---

## Resumen práctico para el informe

- **Estructuras clave y complejidades**: tabla hash (usuarios) → **O(1)**; cola FIFO → **O(1)**; cola prioridad (heap) → **O(log n)**; árbol anuncios (balanceado) → **O(log n)**; backups/restore → **O(N)**.
- **Operaciones globales**: reposición diaria de tokens **O(u)** (batch) — usar lazy update para convertir en O(1) amortizado; selección/actualización de anuncios: usar max‑heap o árbol balanceado para mantener O(log a).
- **Recomendaciones**: prefiera estructuras balanceadas (AVL/RB) o heaps indexados para garantizar límites en peor caso; use lazy updates y caching para reducir costes en operaciones masivas.

---

### Cómo usar
- Copia este archivo como `RNF_Plataforma_Juegos_Cloud_BigO.md` y pégalo en tu repositorio GitHub.
- Si quieres que lo exporte en otro formato (CSV, .md con frontmatter, o README listo para GitHub), dímelo.

