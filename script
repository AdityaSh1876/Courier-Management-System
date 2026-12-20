// Admin login validation
document.getElementById('loginForm')?.addEventListener('submit', function(e) {
    e.preventDefault();
    const username = document.getElementById('username').value.trim();
    const password = document.getElementById('password').value.trim();
    const errorMsg = document.getElementById('error-msg');

    // Hardcoded admin credentials
    if(username === 'admin' && password === 'admin123') {
        localStorage.setItem('loggedIn', 'true');
        window.location.href = 'admin.html';
    } else {
        errorMsg.textContent = 'Invalid username or password';
    }
});

// Check login status on dashboard
if(window.location.pathname.includes('admin.html')) {
    const loggedIn = localStorage.getItem('loggedIn');
    if(!loggedIn) {
        window.location.href = 'login.html';
    }
}

// Logout function
function logout() {
    localStorage.removeItem('loggedIn');
    window.location.href = 'login.html';
}

// Dummy courier tracking
function trackCourier(id) {
    const statuses = ["Dispatched", "In Transit", "Out for Delivery", "Delivered"];
    let current = document.getElementById('status-' + id).textContent;
    let index = statuses.indexOf(current);
    index = (index + 1) % statuses.length;
    document.getElementById('status-' + id).textContent = statuses[index];
    alert(`Courier ${id} status updated to "${statuses[index]}"`);
}
