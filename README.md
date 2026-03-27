# Laboratorio de Geolocalización con Node.js, Nominatim y OSRM 

Este proyecto es un microservicio intermediario (proxy) construido con Express que consume las APIs abiertas de OpenStreetMap para calcular direcciones y rutas.

## Cómo ejecutar el proyecto
1. Instalar dependencias: `npm install`
2. Iniciar el servidor: `npm run dev`
3. Abrir en el navegador: `http://localhost:3000`

## Rutas de prueba en Arequipa

Se ha probado el sistema con las siguientes coordenadas (Origen -> Destino):

1. **Plaza de Armas al Mirador de Yanahuara:**
   - Origen: Lat: -16.3988, Lon: -71.5369
   - Destino: Lat: -16.3857, Lon: -71.5417

2. **Mall Aventura Porongoche a la UNSA:**
   - Origen: Lat: -16.4111, Lon: -71.5160
   - Destino: Lat: -16.4042, Lon: -71.5265

3. **Aeropuerto al Terminal Terrestre:**
   - Origen: Lat: -16.3421, Lon: -71.5684
   - Destino: Lat: -16.4253, Lon: -71.5484

4. **Ruta extra de prueba:**
   - Origen: Lat: -16.406733, Lon: -71.547324
   - Destino: Lat: -16.390490, Lon: -71.546254