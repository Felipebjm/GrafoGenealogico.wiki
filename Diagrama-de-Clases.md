bc.. 
┌──────────────────────────────────────────────────────────────────┐
│                        LÓGICA DE NEGOCIO                         │
├──────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                       GrafoPersonas                         │ │
│  │                                                             │ │
│  │ - ObservableCollection<Persona> Personas                    │ │
│  │ - Dictionary<Guid, List<Guid>> Adyacencias                  │ │
│  │                                                             │ │
│  │ Métodos:                                                    │ │
│  │ + AgregarPersona(Persona)                                   │ │
│  │ + AgregarRelacionBidireccional(Persona, Persona)            │ │
│  │ + BuscarPersonaPorNombre(string)                            │ │
│  │ + BuscarPersonaPorId(Guid)                                  │ │
│  │ + BuscarPersonaPorCedula(int)                               │ │
│  │ + ObtenerPersonasRelacionadas(Persona)                      │ │
│  │ + CalcularDistanciasConVecinos(Persona)                     │ │
│  │ + ObtenerParMasCercano()                                    │ │
│  │ + ObtenerParMasLejano()                                     │ │
│  │ + CalcularDistanciaPromedio()                               │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    EstadisticasFamilia                      │ │
│  │                                                             │ │
│  │ - List<Persona> _personas                                   │ │
│  │                                                             │ │
│  │ Clases internas:                                            │ │
│  │ • ParDistancia                                              │ │
│  │ • EstadisticasCalculadas                                    │ │
│  │                                                             │ │
│  │ Métodos:                                                    │ │
│  │ + AgregarPersona(Persona)                                   │ │
│  │ + RemoverPersona(string)                                    │ │
│  │ + CalcularEstadisticas()                                    │ │
│  │ + ObtenerPersonas()                                         │ │
│  │ + ContarPersonas()                                          │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                        MODELO DE DATOS                           │
├──────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                           Persona                           │ │
│  │                                                             │ │
│  │ Propiedades:                                                │ │
│  │ • string Id                                                 │ │
│  │ • string Nombre                                             │ │
│  │ • string Apellido                                           │ │
│  │ • int Cedula                                                │ │
│  │ • DateTime FechaNacimiento                                  │ │
│  │ • DateTime? FechaFallecimiento                              │ │
│  │ • double PosicionX                                          │ │
│  │ • double PosicionY                                          │ │
│  │ • string? RutaFoto                                          │ │
│  │ • string? LugarNacimiento                                   │ │
│  │                                                             │ │
│  │ Propiedades calculadas:                                     │ │
│  │ • bool EstaVivo                                             │ │
│  │ • int Edad                                                  │ │
│  │ • string NombreCompleto                                     │ │
│  │                                                             │ │
│  │ Métodos:                                                    │ │
│  │ + CalcularDistancia(Persona) : double                       │ │
│  │ + ToString() : string                                       │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘

┌─────────────────┐    navegar    ┌───────────────────────────┐
│   MainWindow    │─────────────▶│       UserControls        │
│                 │               │                           │
│ • Coordinación  │               │ • AgregarFamiliarCtrl     │
│ • Estado global │               │ • EstadisticasCtrl        │
│ • Navegación    │               │ • MapaControl             │
└─────────────────┘               └───────────────────────────┘
         │                                      │
         │ inyecta                              │ interactúa
         ▼                                      ▼
┌─────────────────┐    gestiona    ┌───────────────────────────┐
│  GrafoPersonas  │ ─────────────▶│          Persona           │
│                 │                │                           │
│ • Colecciones   │                │ • Datos                   │
│ • Relaciones    │                │ • Cálculos                │
│ • Algoritmos    │                │ • Validación              │
└─────────────────┘                └───────────────────────────┘
         │                                      ▲
         │ calcula                              │
         ▼                                      │
┌───────────────────────────┐     utiliza      ─┘
│     EstadisticasFamilia   │
│ • Métricas                │
│ • Análisis                │
│ • Reportes                │
└───────────────────────────┘
