# Jarvis-mobile
import React, { useState, useRef } from "react";
import {
  View, Text, TextInput, TouchableOpacity, FlatList,
  StyleSheet, KeyboardAvoidingView, Platform, ActivityIndicator,
} from "react-native";
import * as Speech from "expo-speech";

// Kendi sunucu adresini yaz. API anahtarını uygulamaya GÖMME;
// anahtar sunucuda kalsın, uygulama sunucuya istek atsın.
const BACKEND_URL = "https://SUNUCU-ADRESIN/chat";

export default function App() {
  const [messages, setMessages] = useState([
    { id: "0", role: "assistant", text: "Merhaba, ben Jarvis. Nasıl yardımcı olabilirim?" },
  ]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const [speak, setSpeak] = useState(true);
  const listRef = useRef(null);

  const send = async () => {
    const text = input.trim();
    if (!text || loading) return;
    const userMsg = { id: Date.now().toString(), role: "user", text };
    const history = [...messages, userMsg];
    setMessages(history);
    setInput("");
    setLoading(true);

    try {
      const res = await fetch(BACKEND_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          messages: history.map((m) => ({ role: m.role, content: m.text })),
        }),
      });
      const data = await res.json();
      const reply = data.reply || "Bir cevap alamadım.";
      setMessages((prev) => [...prev, { id: Date.now() + "a", role: "assistant", text: reply }]);
      if (speak) Speech.speak(reply, { language: "tr-TR" });
    } catch (e) {
      setMessages((prev) => [
        ...prev,
        { id: Date.now() + "e", role: "assistant", text: "Bağlantı hatası. Sunucu adresini kontrol et." },
      ]);
    } finally {
      setLoading(false);
    }
  };

  return (
    <KeyboardAvoidingView
      style={s.container}
      behavior={Platform.OS === "ios" ? "padding" : undefined}
    >
      <View style={s.header}>
        <Text style={s.title}>Jarvis</Text>
        <TouchableOpacity
          onPress={() => { Speech.stop(); setSpeak(!speak); }}
        >
          <Text style={s.toggle}>{speak ? "🔊 Ses açık" : "🔇 Ses kapalı"}</Text>
        </TouchableOpacity>
      </View>

      <FlatList
        ref={listRef}
        data={messages}
        keyExtractor={(m) => m.id}
        contentContainerStyle={{ padding: 12 }}
        onContentSizeChange={() => listRef.current?.scrollToEnd({ animated: true })}
        renderItem={({ item }) => (
          <View style={[s.bubble, item.role === "user" ? s.user : s.bot]}>
            <Text style={s.msg}>{item.text}</Text>
          </View>
        )}
      />

      {loading && <ActivityIndicator style={{ margin: 8 }} color="#4f8cff" />}

      <View style={s.inputRow}>
        <TextInput
          style={s.input}
          value={input}
          onChangeText={setInput}
          placeholder="Bir şey yaz..."
          placeholderTextColor="#888"
          onSubmitEditing={send}
          returnKeyType="send"
        />
        <TouchableOpacity style={s.btn} onPress={send}>
          <Text style={s.btnText}>Gönder</Text>
        </TouchableOpacity>
      </View>
    </KeyboardAvoidingView>
  );
}

const s = StyleSheet.create({
  container: { flex: 1, backgroundColor: "#0e1117" },
  header: {
    flexDirection: "row", justifyContent: "space-between", alignItems: "center",
    paddingTop: 56, paddingHorizontal: 16, paddingBottom: 12,
    borderBottomWidth: 1, borderBottomColor: "#222",
  },
  title: { color: "#fff", fontSize: 22, fontWeight: "700" },
  toggle: { color: "#9ab", fontSize: 14 },
  bubble: { maxWidth: "80%", padding: 12, borderRadius: 14, marginBottom: 8 },
  user: { alignSelf: "flex-end", backgroundColor: "#2b5cff" },
  bot: { alignSelf: "flex-start", backgroundColor: "#1c2230" },
  msg: { color: "#fff", fontSize: 16 },
  inputRow: { flexDirection: "row", padding: 10, paddingBottom: 28, gap: 8 },
  input: {
    flex: 1, backgroundColor: "#1c2230", color: "#fff",
    borderRadius: 20, paddingHorizontal: 16, paddingVertical: 10, fontSize: 16,
  },
  btn: { backgroundColor: "#4f8cff", borderRadius: 20, paddingHorizontal: 18, justifyContent: "center" },
  btnText: { color: "#fff", fontWeight: "600" },
});
