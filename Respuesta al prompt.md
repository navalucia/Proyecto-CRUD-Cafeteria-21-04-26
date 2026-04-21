¡Hola! Como desarrollador de software, me encanta la estructura de este proyecto. Vamos a construir una solución robusta que no solo se queda en el código, sino que integra la metodología de **Agentes de IA con Antigravity** para orquestar el desarrollo.

Aquí tienes la guía definitiva para tu práctica dirigida.

---

## 1. Metodología de Agentes (Antigravity)
Para este CRUD de cafetería, no solo programamos; diseñamos una fuerza de trabajo digital.

| Agente | Rol | Skill (Habilidad) |
| :--- | :--- | :--- |
| **Architect-Bot** | Diseñador de Estructura | Definir `pubspec.yaml` y arquitectura de carpetas. |
| **Firebase-Agent** | Especialista en Datos | Configurar la conexión con Firestore y esquemas de datos. |
| **Logic-Coder** | Desarrollador Backend | Implementar las funciones de Crear, Leer, Actualizar y Borrar. |
| **UI-Master** | Diseñador de Interfaz | Crear formularios y listas de bebidas atractivas. |

### Flujo de Trabajo
1.  **Definición:** El Architect crea el entorno.
2.  **Configuración:** El Firebase-Agent establece el "puente" con la consola.
3.  **Implementación:** El Logic-Coder genera el servicio CRUD.
4.  **Entrega:** El UI-Master conecta la lógica con la pantalla del usuario.

---

## 2. Preparación del Entorno y Firebase

### Paso 1: Creación del Proyecto
Abre tu terminal y ejecuta:
```bash
flutter create crudcafeteria
cd crudcafeteria
```

### Paso 2: Configuración en Consola Firebase
1. Ve a [Firebase Console](https://console.firebase.google.com/).
2. Crea un proyecto llamado `crudcafeteria`.
3. Registra tu app (Android/iOS) y descarga el archivo `google-services.json`.
4. En el menú lateral, ve a **Firestore Database** y haz clic en **Crear base de datos**.
5. Crea una colección llamada `bebidas`.

### Paso 3: Integración de Librerías
En tu archivo `pubspec.yaml`, añade las dependencias bajo `dependencies:`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  cloud_firestore: ^4.14.0
```
Luego ejecuta `flutter pub get` en la terminal.

---

## 3. Estructura de Carpetas Sugerida
Para mantener el orden profesional:
```text
crudcafeteria/
├── lib/
│   ├── models/          # Definición de la Bebida
│   ├── services/        # Lógica de Firebase (CRUD)
│   ├── screens/         # Interfaces de usuario
│   └── main.dart        # Punto de entrada
```

---

## 4. Implementación del Código (Totalmente Funcional)

### Modelo: `lib/models/bebida_model.dart`
```dart
class Bebida {
  String id;
  String nombre;
  String tipo;
  double precio;

  Bebida({required this.id, required this.nombre, required this.tipo, required this.precio});

  // Convertir de Firestore a Objeto
  factory Bebida.fromFirestore(Map<String, dynamic> data, String id) {
    return Bebida(
      id: id,
      nombre: data['nombre'] ?? '',
      tipo: data['tipo'] ?? '',
      precio: (data['precio'] ?? 0).toDouble(),
    );
  }

  // Convertir de Objeto a Map para enviar a Firestore
  Map<String, dynamic> toMap() {
    return {
      'nombre': nombre,
      'tipo': tipo,
      'precio': precio,
    };
  }
}
```

### Servicio CRUD: `lib/services/firebase_service.dart`
Aquí es donde el **Logic-Coder** brilla:
```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/bebida_model.dart';

class FirebaseService {
  final CollectionReference _db = FirebaseFirestore.instance.collection('bebidas');

  // CREATE
  Future<void> addBebida(String nombre, String tipo, double precio) async {
    await _db.add({'nombre': nombre, 'tipo': tipo, 'precio': precio});
  }

  // READ (Stream para actualizaciones en tiempo real)
  Stream<List<Bebida>> getBebidas() {
    return _db.snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Bebida.fromFirestore(doc.data() as Map<String, dynamic>, doc.id)).toList());
  }

  // UPDATE
  Future<void> updateBebida(String id, String nombre, String tipo, double precio) async {
    await _db.doc(id).update({'nombre': nombre, 'tipo': tipo, 'precio': precio});
  }

  // DELETE
  Future<void> deleteBebida(String id) async {
    await _db.doc(id).delete();
  }
}
```

### Interfaz Principal: `lib/screens/home_screen.dart`


```dart
import 'package:flutter/material.dart';
import '../services/firebase_service.dart';
import '../models/bebida_model.dart';

class HomeScreen extends StatelessWidget {
  final FirebaseService _service = FirebaseService();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Cafetería CRUD")),
      body: StreamBuilder<List<Bebida>>(
        stream: _service.getBebidas(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          var bebidas = snapshot.data!;
          return ListView.builder(
            itemCount: bebidas.length,
            itemBuilder: (context, index) {
              return ListTile(
                title: Text(bebidas[index].nombre),
                subtitle: Text("${bebidas[index].tipo} - \$${bebidas[index].precio}"),
                trailing: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(icon: Icon(Icons.edit), onPressed: () => _mostrarForm(context, bebidas[index])),
                    IconButton(icon: Icon(Icons.delete, color: Colors.red), onPressed: () => _service.deleteBebida(bebidas[index].id)),
                  ],
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _mostrarForm(context, null),
      ),
    );
  }

  void _mostrarForm(BuildContext context, Bebida? bebida) {
    final nomCtrl = TextEditingController(text: bebida?.nombre ?? "");
    final tipoCtrl = TextEditingController(text: bebida?.tipo ?? "");
    final precioCtrl = TextEditingController(text: bebida?.precio.toString() ?? "");

    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (context) => Padding(
        padding: EdgeInsets.only(bottom: MediaQuery.of(context).viewInsets.bottom, left: 20, right: 20, top: 20),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(controller: nomCtrl, decoration: InputDecoration(labelText: "Nombre")),
            TextField(controller: tipoCtrl, decoration: InputDecoration(labelText: "Tipo (Caliente/Fría)")),
            TextField(controller: precioCtrl, decoration: InputDecoration(labelText: "Precio"), keyboardType: TextInputType.number),
            SizedBox(height: 20),
            ElevatedButton(
              child: Text(bebida == null ? "Agregar" : "Actualizar"),
              onPressed: () {
                if (bebida == null) {
                  _service.addBebida(nomCtrl.text, tipoCtrl.text, double.parse(precioCtrl.text));
                } else {
                  _service.updateBebida(bebida.id, nomCtrl.text, tipoCtrl.text, double.parse(precioCtrl.text));
                }
                Navigator.pop(context);
              },
            )
          ],
        ),
      ),
    );
  }
}
```

### Archivo Principal: `lib/main.dart`
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Inicialización vital
  runApp(MaterialApp(home: HomeScreen(), debugShowCheckedModeBanner: false));
}
```

---

## 5. Resumen para Estudiantes
1.  **Antigravity** nos permite pensar en el código como tareas delegadas a especialistas.
2.  **Firebase Core** es el motor que conecta Flutter con Google.
3.  **Firestore** guarda los datos en documentos y colecciones (JSON-like).
4.  **Streams** permiten que la app se actualice sola cuando cambias algo en la consola.
