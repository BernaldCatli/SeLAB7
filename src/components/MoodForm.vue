<template>
  <div class="mood-container">
    <h2>Mood Check-in</h2>
    <div class="input-group">
      <input v-model="name" placeholder="Enter your name" />
      <textarea v-model="mood" placeholder="How are you feeling today?"></textarea>
      <button @click="submitMood" :disabled="loading">
        {{ loading ? 'Sending...' : 'Submit' }}
      </button>
    </div>

    <div v-if="aiResponse" class="ai-box">
      <h3>AI Advisor:</h3>
      <p>{{ aiResponse }}</p>
    </div>

    <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const name = ref('');
const mood = ref('');
const aiResponse = ref('');
const errorMessage = ref('');
const loading = ref(false);

// Backend API URL
const API_URL = "http://localhost:5000/api/mood";

const submitMood = async () => {
  console.log("🌟 User clicked submit button");
  console.log("Name entered:", name.value);
  console.log("User mood value:", mood.value); // Fixed here

  if (!name.value || !mood.value) {
    console.log("❌ Submission blocked: Name or mood missing");
    errorMessage.value = "Please fill in both fields.";
    return;
  }

  loading.value = true;
  errorMessage.value = '';
  aiResponse.value = '';

  try {
    console.log("🚀 Sending POST request to backend...");

    const response = await fetch(API_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ name: name.value, mood: mood.value })
    });

    console.log("API response status:", response.status);

    const data = await response.json();
    console.log("API response data:", data);

    if (data.ai_response) {
      aiResponse.value = data.ai_response;
      console.log("✅ Mood successfully saved and AI responded:", data.ai_response);

      // Clear inputs after successful submission
      name.value = '';
      mood.value = '';
    } else {
      aiResponse.value = "The AI is thinking... but didn't give a specific answer. Try again!";
      console.log("⚠️ AI response missing in backend data.");
    }
  } catch (error) {
    console.error("❌ API request failed:", error);
    errorMessage.value = "Error: Could not reach backend!";
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.mood-container { 
  max-width: 450px; 
  margin: 5rem auto; 
  padding: 30px;
  text-align: center; 
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  border: 1px solid #ccc;
  border-radius: 20px;
  box-shadow: 0 8px 16px rgba(0,0,0,0.15);
  background: linear-gradient(145deg, #f5f7fa, #e4ebf5);
}
.input-group { display: flex; flex-direction: column; gap: 15px; }
input, textarea { 
  padding: 14px; 
  border-radius: 10px; 
  border: 1px solid #bbb; 
  font-size: 1rem;
  transition: border-color 0.3s;
}
input:focus, textarea:focus { border-color: #42b983; outline: none; }
textarea { min-height: 120px; resize: vertical; }
button { 
  padding: 14px; 
  background: #2c3e50; 
  color: #fff; 
  border: none; 
  border-radius: 10px;
  cursor: pointer; 
  font-weight: bold;
  transition: background 0.3s;
}
button:hover { background: #1f2a38; }
button:disabled { background: #aaa; cursor: not-allowed; }
.ai-box { 
  margin-top: 25px; 
  padding: 20px; 
  background: #f0f4f8; 
  border-radius: 15px; 
  border-left: 6px solid #2c3e50; 
  text-align: left;
}
.ai-box h3 { margin-top: 0; color: #2c3e50; }
.error { color: #e74c3c; margin-top: 15px; font-weight: bold; }
</style>