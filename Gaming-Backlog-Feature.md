## **Σκοπός**
Το Gaming Backlog feature επιτρέπει στους χρήστες να διαχειρίζονται τη λίστα των παιχνιδιών τους, κατηγοριοποιώντας τα ως:
- **To Play** (θέλουν να παίξουν)
- **Playing** (παίζουν αυτή τη στιγμή)
- **Completed** (ολοκληρωμένα)
- **Dropped** (παράτησαν)

Οι χρήστες θα μπορούν να αναζητούν παιχνίδια μέσω του **RAWG API**, να επιλέγουν την κατάστασή τους και να τα αποθηκεύουν στο **Supabase**.

---

## **Βήματα Υλοποίησης**

### **1️⃣ User Authentication (Prerequisite)**
- **Setup Supabase authentication** (Email/Password, πιθανώς OAuth π.χ. Google)
- **Δημιουργία users table στο Supabase**
- **Υλοποίηση login/register/logout στο Next.js**
- **UI για authentication**

---

### **2️⃣ Database Schema στο Supabase**
#### **Πίνακας `users`**
- `id` (UUID, primary key)
- `email` (unique)
- `username`
- `created_at`

#### **Πίνακας `backlog`**
- `id` (UUID, primary key)
- `user_id` (foreign key στο users)
- `game_id` (TEXT, από RAWG API)
- `game_name` (TEXT)
- `game_image` (TEXT)
- `status` (ENUM: `to play`, `playing`, `completed`, `dropped`)
- `notes` (TEXT, προαιρετικά σχόλια του χρήστη)
- `rating` (INT, 1-10, προαιρετικό)
- `updated_at` (TIMESTAMP)

---

### **3️⃣ RAWG API Integration**
- Αναζήτηση παιχνιδιών από το **RAWG API**.
- UI για **autocomplete search** με εικόνες & πληροφορίες παιχνιδιών.
- Επιλογή παιχνιδιού → **άνοιγμα dialog** για επιλογή status & αποθήκευση στο backlog.

---

### **4️⃣ UI για το Gaming Backlog**
- Προβολή backlog ανά κατηγορία (To Play, Playing, Completed, Dropped).
- CRUD λειτουργίες (προσθήκη, επεξεργασία, διαγραφή παιχνιδιών).
- **Save & Update Mechanism** → Συγχρονισμός με Supabase.
- Σχεδιασμός UI για εύκολη διαχείριση (πιθανώς grid/list view).

---

## **Μελλοντικά Features (Stretch Goals)**
- **Wishlist**: Λίστα παιχνιδιών που θέλουν να αγοράσουν.
- **Friends List**: Δυνατότητα κοινής προβολής backlog με φίλους.
- **Achievements**: Gamification (badges για ολοκλήρωση παιχνιδιών).
- **Sorting & Filtering**: Φίλτρα και ταξινόμηση backlog (rating, είδος, ώρες παιχνιδιού).

---

## **Επόμενα Βήματα**
✅ Καταγραφή του πλάνου ✅
🔜 Έναρξη υλοποίησης **User Authentication** (Supabase setup & Login/Register UI)

