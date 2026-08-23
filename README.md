# Inventorily
Inventory tracker for marketplace and eBay sellers
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#1a1a2e">
<title>My Inventory</title>
<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
}
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background: #0f0f1a;
  color: #e0e0e0;
  min-height: 100vh;
  padding-bottom: 80px;
}
header {
  background: #1a1a2e;
  padding: 16px;
  text-align: center;
  position: sticky;
  top: 0;
  z-index: 10;
  border-bottom: 1px solid #2a2a4a;
}
header h1 {
  font-size: 1.4rem;
  font-weight: 600;
  color: #fff;
}
.container {
  padding: 16px;
  max-width: 600px;
  margin: 0 auto;
}
.item-card {
  background: #1a1a2e;
  border-radius: 12px;
  padding: 14px;
  margin-bottom: 12px;
  border: 1px solid #2a2a4a;
}
.item-card h3 {
  font-size: 1.1rem;
  margin-bottom: 6px;
  color: #fff;
}
.item-card .notes {
  font-size: 0.9rem;
  color: #aaa;
  white-space: pre-wrap;
  margin-bottom: 10px;
}
.photos {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  padding-bottom: 4px;
}
.photos img {
  height: 80px;
  width: 80px;
  object-fit: cover;
  border-radius: 8px;
  flex-shrink: 0;
}
.card-actions {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}
.card-actions button {
  flex: 1;
  padding: 8px;
  border: none;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 500;
}
.edit-btn {
  background: #3a3a5c;
  color: #fff;
}
.delete-btn {
  background: #4a1a1a;
  color: #ff6b6b;
}
.empty {
  text-align: center;
  padding: 40px 20px;
  color: #666;
}
.fab {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: #4f46e5;
  color: white;
  border: none;
  font-size: 28px;
  box-shadow: 0 4px 12px rgba(79, 70, 229, 0.4);
  z-index: 20;
}
.modal {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.7);
  z-index: 30;
  align-items: flex-end;
}
.modal.active {
  display: flex;
}
.modal-content {
  background: #1a1a2e;
  width: 100%;
  border-radius: 20px 20px 0 0;
  padding: 20px;
  max-height: 90vh;
  overflow-y: auto;
}
.modal-content h2 {
  margin-bottom: 16px;
  font-size: 1.2rem;
}
label {
  display: block;
  font-size: 0.85rem;
  color: #aaa;
  margin-bottom: 4px;
  margin-top: 12px;
}
input[type="text"],
textarea {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: 1px solid #3a3a5c;
  background: #0f0f1a;
  color: #fff;
  font-size: 1rem;
}
textarea {
  min-height: 80px;
  resize: vertical;
}
.photo-preview {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 10px;
}
.photo-preview img {
  width: 70px;
  height: 70px;
  object-fit: cover;
  border-radius: 8px;
}
.photo-upload {
  margin-top: 12px;
}
.photo-upload input {
  display: none;
}
.photo-upload label {
  display: inline-block;
  background: #3a3a5c;
  color: #fff;
  padding: 10px 16px;
  border-radius: 8px;
  font-size: 0.9rem;
  margin-top: 0;
}
.modal-actions {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}
.modal-actions button {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
}
.save-btn {
  background: #4f46e5;
  color: white;
}
.cancel-btn {
  background: #3a3a5c;
  color: #ccc;
}
</style>
</head>
<body>
<header>
  <h1>My Inventory</h1>
</header>

<div class="container" id="list"></div>

<button class="fab" onclick="openModal()">+</button>

<div class="modal" id="modal">
  <div class="modal-content">
    <h2 id="modalTitle">Add Item</h2>
    
    <label>Name</label>
    <input type="text" id="itemName" placeholder="Item name">
    
    <label>Notes</label>
    <textarea id="itemNotes" placeholder="Any details..."></textarea>
    
    <div class="photo-upload">
      <label for="photoInput">Add Photos</label>
      <input type="file" id="photoInput" accept="image/*" multiple onchange="handlePhotos(event)">
    </div>
    
    <div class="photo-preview" id="photoPreview"></div>
    
    <div class="modal-actions">
      <button class="cancel-btn" onclick="closeModal()">Cancel</button>
      <button class="save-btn" onclick="saveItem()">Save</button>
    </div>
  </div>
</div>

<script>
let items = JSON.parse(localStorage.getItem('inventoryItems') || '[]');
let editingId = null;
let tempPhotos = [];

function render() {
  const list = document.getElementById('list');
  if (items.length === 0) {
    list.innerHTML = '<div class="empty">No items yet.<br>Tap + to add one.</div>';
    return;
  }
  list.innerHTML = items.map(item => `
    <div class="item-card">
      <h3>${escapeHtml(item.name)}</h3>
      <div class="notes">${escapeHtml(item.notes || '')}</div>
      ${item.photos && item.photos.length ? `
        <div class="photos">
          ${item.photos.map(p => `<img src="${p}" onclick="window.open(this.src)">`).join('')}
        </div>
      ` : ''}
      <div class="card-actions">
        <button class="edit-btn" onclick="editItem('${item.id}')">Edit</button>
        <button class="delete-btn" onclick="deleteItem('${item.id}')">Delete</button>
      </div>
    </div>
  `).join('');
}

function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

function openModal(id = null) {
  editingId = id;
  tempPhotos = [];
  document.getElementById('photoPreview').innerHTML = '';
  document.getElementById('itemName').value = '';
  document.getElementById('itemNotes').value = '';
  document.getElementById('modalTitle').textContent = id ? 'Edit Item' : 'Add Item';
  
  if (id) {
    const item = items.find(i => i.id === id);
    if (item) {
      document.getElementById('itemName').value = item.name;
      document.getElementById('itemNotes').value = item.notes || '';
      tempPhotos = [...(item.photos || [])];
      showPreview();
    }
  }
  document.getElementById('modal').classList.add('active');
}

function closeModal() {
  document.getElementById('modal').classList.remove('active');
  editingId = null;
  tempPhotos = [];
}

function handlePhotos(e) {
  const files = Array.from(e.target.files);
  files.forEach(file => {
    const reader = new FileReader();
    reader.onload = (ev) => {
      tempPhotos.push(ev.target.result);
      showPreview();
    };
    reader.readAsDataURL(file);
  });
  e.target.value = '';
}

function showPreview() {
  const preview = document.getElementById('photoPreview');
  preview.innerHTML = tempPhotos.map((p, i) => `
    <img src="${p}" onclick="removePhoto(${i})">
  `).join('');
}

function removePhoto(index) {
  tempPhotos.splice(index, 1);
  showPreview();
}

function saveItem() {
  const name = document.getElementById('itemName').value.trim();
  if (!name) {
    alert('Please enter a name');
    return;
  }
  const notes = document.getElementById('itemNotes').value.trim();
  
  if (editingId) {
    const index = items.findIndex(i => i.id === editingId);
    if (index !== -1) {
      items[index] = { ...items[index], name, notes, photos: tempPhotos };
    }
  } else {
    items.unshift({
      id: Date.now().toString(),
      name,
      notes,
      photos: tempPhotos
    });
  }
  
  localStorage.setItem('inventoryItems', JSON.stringify(items));
  closeModal();
  render();
}

function editItem(id) {
  openModal(id);
}

function deleteItem(id) {
  if (confirm('Delete this item?')) {
    items = items.filter(i => i.id !== id);
    localStorage.setItem('inventoryItems', JSON.stringify(items));
    render();
  }
}

render();
</script>
</body>
</html>