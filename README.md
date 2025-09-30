## Hi there 👋

<!--
**esmeecouriers/EsmeeCouriers** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
From 0000000000000000000000000000000000000000 Mon Sep 17 00:00:00 2001
From: EsmeeCouriers <noreply@esmee.co.za>
Date: Tue, 30 Sep 2025 10:55:00 +0200
Subject: [PATCH] Booking & Wallet Scaffold with Supabase + NextAuth

---
 prisma/schema.prisma
+++ b/prisma/schema.prisma
@@
+model User {
+  id        String   @id @default(cuid())
+  email     String   @unique
+  name      String?
+  wallet    Wallet?
+  bookings  Booking[]
+  createdAt DateTime @default(now())
+}
+
+model Wallet {
+  id        String   @id @default(cuid())
+  userId    String   @unique
+  balance   Float    @default(0.0)
+  user      User     @relation(fields: [userId], references: [id])
+  topUps    TopUp[]
+}
+
+model Booking {
+  id        String   @id @default(cuid())
+  userId    String
+  pickup    String
+  dropoff   String
+  weight    Float
+  distance  Float
+  price     Float
+  status    String   @default("pending")
+  user      User     @relation(fields: [userId], references: [id])
+  createdAt DateTime @default(now())
+}
+
+model TopUp {
+  id        String   @id @default(cuid())
+  walletId  String
+  amount    Float
+  wallet    Wallet   @relation(fields: [walletId], references: [id])
+  createdAt DateTime @default(now())
+}
+
+
 lib/prisma.js
+++ b/lib/prisma.js
@@
+import { PrismaClient } from '@prisma/client';
+const prisma = new PrismaClient();
+export default prisma;
+
+
 pages/api/auth/[...nextauth].js
+++ b/pages/api/auth/[...nextauth].js
@@
+import NextAuth from 'next-auth';
+import Providers from 'next-auth/providers';
+import { SupabaseAdapter } from '@next-auth/supabase-adapter';
+
+export default NextAuth({
+  providers: [
+    Providers.Email({
+      server: {
+        host: process.env.SMTP_HOST,
+        port: process.env.SMTP_PORT,
+        auth: {
+          user: process.env.SMTP_USER,
+          pass: process.env.SMTP_PASS
+        }
+      },
+      from: process.env.SMTP_FROM
+    })
+  ],
+  adapter: SupabaseAdapter({
+    url: process.env.NEXT_PUBLIC_SUPABASE_URL,
+    secret: process.env.SUPABASE_SERVICE_ROLE_KEY
+  }),
+  secret: process.env.NEXTAUTH_SECRET
+});
+
+
 pages/booking.js
+++ b/pages/booking.js
@@
+import { useState } from 'react';
+import prisma from '../lib/prisma';
+import { useSession } from 'next-auth/react';
+
+export default function BookingPage() {
+  const { data: session } = useSession();
+  const [pickup, setPickup] = useState('');
+  const [dropoff, setDropoff] = useState('');
+  const [weight, setWeight] = useState(0);
+  const [distance, setDistance] = useState(0);
+  const [price, setPrice] = useState(0);
+
+  const baseRate = 50;
+  const freightGuard = 11.5;
+  const ratePerKm = 5; // placeholder
+  const ratePerKg = 2; // placeholder
+  const fuelLevy = 0.15; // 15%
+
+  const calculatePrice = () => {
+    let total = baseRate + freightGuard + distance*ratePerKm + weight*ratePerKg;
+    total += total*fuelLevy;
+    setPrice(total.toFixed(2));
+  }
+
+  const handleSubmit = async (e) => {
+    e.preventDefault();
+    const res = await fetch('/api/bookings', {
+      method: 'POST',
+      headers: { 'Content-Type': 'application/json' },
+      body: JSON.stringify({ pickup, dropoff, weight, distance })
+    });
+    if(res.ok) alert('Booking submitted!');
+  }
+
+  return (
+    <div>
+      <h1>Book a Delivery</h1>
+      {!session ? <p>Please login to book</p> :
+      <form onSubmit={handleSubmit}>
+        <input placeholder="Pickup" value={pickup} onChange={e=>setPickup(e.target.value)} required />
+        <input placeholder="Dropoff" value={dropoff} onChange={e=>setDropoff(e.target.value)} required />
+        <input type="number" placeholder="Weight (kg)" value={weight} onChange={e=>setWeight(Number(e.target.value))} required />
+        <input type="number" placeholder="Distance (km)" value={distance} onChange={e=>setDistance(Number(e.target.value))} required />
+        <button type="button" onClick={calculatePrice}>Calculate Price</button>
+        <p>Price: R{price}</p>
+        <button type="submit">Submit Booking</button>
+      </form>
+      }
+    </div>
+  );
+}
+
+
 pages/wallet.js
+++ b/pages/wallet.js
@@
+import { useState, useEffect } from 'react';
+import { useSession } from 'next-auth/react';
+
+export default function WalletPage() {
+  const { data: session } = useSession();
+  const [balance, setBalance] = useState(0);
+
+  useEffect(() => {
+    // TODO: fetch wallet balance from DB
+    setBalance(0);
+  }, []);
+
+  return (
+    <div>
+      <h1>Your Wallet</h1>
+      {!session ? <p>Please login to view your wallet</p> :
+      <div>
+        <p>Balance: R{balance}</p>
+        <button>Top Up</button>
+      </div>
+      }
+    </div>
+  );
+}
+
-- 
2.42.0
