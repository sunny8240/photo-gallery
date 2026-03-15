# React Photo Gallery

A responsive photo gallery web application built using **React, Vite, and Tailwind CSS**.
The app fetches photos from a public API, displays them in a responsive grid layout, allows users to search photos by author name, and mark photos as favourites with persistence using localStorage.

---

## Features

* Fetch photos from the **Picsum Photos API**
* Display images in a **responsive grid layout**
* **Real-time search filtering** by author name
* **Favourite toggle** using React `useReducer`
* Favourite photos **persist after page refresh**
* **Loading and error states**
* Clean and responsive UI using **Tailwind CSS**

---

##  Tech Stack

* React
* Vite
* Tailwind CSS
* JavaScript (ES6+)

---

## Project Structure

```
src
 ├── components
 │    └── Gallery.jsx
 ├── hooks
 │    └── useFetchPhotos.js
 ├── reducer
 │    └── favouriteReducer.js
 ├── App.jsx
 ├── main.jsx
 └── index.css
```

---

##  API Used

Photos are fetched from the public API:

```
https://picsum.photos/v2/list?limit=30
```

---

##  Key React Concepts Used

### Custom Hook

`useFetchPhotos` is used to separate API fetching logic from UI components.

### useReducer

`useReducer` manages the favourites state and handles toggling favourite photos.

### useMemo

`useMemo` optimizes the filtering logic so photos are only filtered when necessary.

### useCallback

`useCallback` is used for the search input handler to avoid unnecessary function recreation on each render.

---

##  LocalStorage Persistence

Favourite photo IDs are stored in **localStorage**, ensuring favourites remain saved even after refreshing the page.

---

##  Demo Video

Screen recording explaining the implementation:



---

## 👨 Author

**Sunny Sharma**

BSc Cybersecurity Student
Full Stack Developer and Penetration Tester(learning)

---
