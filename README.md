import React, { useState, useEffect } from "react";
import "./App.css";

function App() {
  const [time, setTime] = useState(new Date());

  useEffect(() => {
    const interval = setInterval(() => {
      setTime(new Date());
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="container">
      <h1>Digital Clock</h1>

      <div className="clock">
        {time.toLocaleTimeString()}
      </div>

      <div className="date">
        {time.toDateString()}
      </div>
    </div>
  );

  * {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  height: 100vh;
  background: #0f172a;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 15px;
  font-family: Arial, sans-serif;
}

h1 {
  font-size: 2.5rem;
}

.clock {
  font-size: 4rem;
  font-weight: bold;
  padding: 20px 40px;
  border: 3px solid #38bdf8;
  border-radius: 15px;
  box-shadow: 0 0 20px rgba(56, 189, 248, 0.5);
}

.date {
  font-size: 1.2rem;
}
}

export default App;
