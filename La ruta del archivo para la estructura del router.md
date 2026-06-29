---
created: 2026-06-29T15:17:45-06:00
modified: 2026-06-29T15:22:27-06:00
---

# La ruta del archivo para la estructura del router

import React, { useState } from "react";
import { View, Text, ScrollView, TouchableOpacity, Alert } from "react-native";
import { useSafeAreaInsets } from "react-native-safe-area-context";

const BARBEROS_MOCK = [
  { id: "1", name: "Carlos Mendoza", role: "Master Barber" },
  { id: "2", name: "Alex Silva", role: "Especialista en barbas" },
];

const SERVICIOS_MOCK = [
  { id: "s1", name: "Corte de Cabello", price: "$15.00" },
  { id: "s2", name: "Corte + Barba Premium", price: "$25.00" },
  { id: "s3", name: "Perfilado de Cejas", price: "$8.00" },
];

const HORARIOS_MOCK = ["09:00 AM", "10:00 AM", "11:30 AM", "02:00 PM", "04:30 PM"];

export default function AgendarCitaScreen() {
  const insets = useSafeAreaInsets();
  
  const [barbero, setBarbero] = useState<string | null>(null);
  const [servicio, setServicio] = useState<string | null>(null);
  const [horario, setHorario] = useState<string | null>(null);

  const handleConfirmarCita = () => {
    if (!barbero || !servicio || !horario) {
      Alert.alert("Error", "Por favor selecciona todos los campos para tu cita.");
      return;
    }
    Alert.alert("¡Éxito!", "Tu cita ha sido agendada correctamente.");
  };

  return (
    <ScrollView 
      className="flex-1 bg-slate-50"
      contentContainerStyle={{
        paddingTop: insets.top + 16,
        paddingBottom: insets.bottom + 24,
        paddingHorizontal: 16
      }}
    >
      <Text className="text-3xl font-bold text-slate-900 mb-2">Reserva tu Cita</Text>
      <Text className="text-slate-500 mb-6">Selecciona los detalles para tu próximo servicio.</Text>

      {/* SECCIÓN 1: SELECCIONAR BARBERO */}
      <View className="mb-6">
        <Text className="text-lg font-semibold text-slate-800 mb-3">1. Selecciona tu Barbero</Text>
        <View className="flex-row flex-wrap gap-2">
          {BARBEROS_MOCK.map((b) => (
            <TouchableOpacity
              key={b.id}
              onPress={() => setBarbero(b.id)}
              className={`p-4 rounded-2xl border flex-1 min-w-[45%] ${
                barbero === b.id ? "bg-black border-black" : "bg-white border-slate-200"
              }`}
            >
              <Text className={`font-bold ${barbero === b.id ? "text-white" : "text-slate-800"}`}>{b.name}</Text>
              <Text className={`text-xs mt-1 ${barbero === b.id ? "text-slate-300" : "text-slate-400"}`}>{b.role}</Text>
            </TouchableOpacity>
          ))}
        </View>
      </View>

      {/* SECCIÓN 2: SELECCIONAR SERVICIO */}
      <View className="mb-6">
        <Text className="text-lg font-semibold text-slate-800 mb-3">2. Elige el Servicio</Text>
        <View className="gap-2">
          {SERVICIOS_MOCK.map((s) => (
            <TouchableOpacity
              key={s.id}
              onPress={() => setServicio(s.id)}
              className={`p-4 rounded-xl border flex-row justify-between items-center ${
                servicio === s.id ? "bg-slate-900 border-slate-900 text-white" : "bg-white border-slate-200"
              }`}
            >
              <Text className={`font-medium ${servicio === s.id ? "text-white" : "text-slate-800"}`}>{s.name}</Text>
              <Text className={`font-bold ${servicio === s.id ? "text-amber-400" : "text-slate-600"}`}>{s.price}</Text>
            </TouchableOpacity>
          ))}
        </View>
      </View>

      {/* SECCIÓN 3: SELECCIONAR HORARIO */}
      <View className="mb-8">
        <Text className="text-lg font-semibold text-slate-800 mb-3">3. Horarios Disponibles</Text>
        <View className="flex-row flex-wrap gap-2">
          {HORARIOS_MOCK.map((h) => (
            <TouchableOpacity
              key={h}
              onPress={() => setHorario(h)}
              className={`px-4 py-3 rounded-full border ${
                horario === h ? "bg-slate-900 border-slate-900" : "bg-white border-slate-200"
              }`}
            >
              <Text className={`font-medium text-sm ${horario === h ? "text-white" : "text-slate-700"}`}>{h}</Text>
            </TouchableOpacity>
          ))}
        </View>
      </View>

      {/* BOTÓN DE ACCIÓN */}
      <TouchableOpacity
        onPress={handleConfirmarCita}
        className="w-full bg-amber-500 py-4 rounded-2xl items-center justify-center shadow-md active:opacity-90"
      >
        <Text className="text-white font-bold text-lg">Confirmar Reserva</Text>
      </TouchableOpacity>
    </ScrollView>
  );
}
