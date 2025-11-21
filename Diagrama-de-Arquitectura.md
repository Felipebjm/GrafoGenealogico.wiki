-Capa de Presentación (WPF)
MainWindow
• Navegación principal
• Coordinación de vistas
• Estado global de la aplicación
• Inyección de dependencias
 
MapaWindow
• Selección de coordenadas
• Interfaz de posicionamiento
• Dialog modal
• Retorno de valores X,Y
 
App.xaml
• Configuración global
• Recursos de aplicación
• Punto de entrada
• Estilos globales

AgregarFamiliarControl
• Formularios de entrada
• Validación de datos
• Gestión de archivos
• Conexiones entre personas
 
EstadisticasControl
• Cálculos estadísticos
• Visualización de métricas
• Reportes dinámicos
• Análisis de datos
 
MapaControl
• Visualización del grafo
• Interacción con nodos
• Renderizado 2D
• Navegación visual

-Capa de Lógica de Negocio
GrafoPersonas
Propiedades:
• ObservableCollection<Persona> Personas
• Dictionary<Guid, List<Guid>> Adyacencias

Métodos Principales:
• AgregarPersona(Persona)
• AgregarRelacionBidireccional()
• BuscarPersonaPorNombre(string)
• BuscarPersonaPorId(Guid)
• BuscarPersonaPorCedula(int)
• ObtenerPersonasRelacionadas()
• CalcularDistanciasConVecinos()
• ObtenerParMasCercano()
• ObtenerParMasLejano()
• CalcularDistanciaPromedio()
 
EstadisticasFamilia
Propiedades:
• List<Persona> _personas

Clases Internas:
• ParDistancia
• EstadisticasCalculadas

Métodos:
• AgregarPersona(Persona)
• RemoverPersona(string)
• CalcularEstadisticas()
• ObtenerPersonas()
• ContarPersonas()

-Capa de Modelo de Datos
Persona
Propiedades Básicas:
• string Id (GUID generado)
• string Nombre
• string Apellido
• int Cedula
• DateTime FechaNacimiento
• DateTime? FechaFallecimiento
• double PosicionX, PosicionY
• string? RutaFoto
• string? LugarNacimiento

Propiedades Calculadas:
• bool EstaVivo
• int Edad
• string NombreCompleto

Métodos:
• CalcularDistancia(Persona) : double
• ToString() : string


