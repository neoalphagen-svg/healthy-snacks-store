
from flask import Flask, render_template, redirect, url_for, session

app = Flask(__name__)
app.secret_key = "change-this-secret-key-before-launch"

products = [
    {"id": 1, "name": "Roasted Makhana", "price": 149, "emoji": "🍿", "desc": "Light, crunchy and delicious"},
    {"id": 2, "name": "Healthy Trail Mix", "price": 199, "emoji": "🥜", "desc": "Nuts, seeds and natural goodness"},
    {"id": 3, "name": "Dry Fruit Bites", "price": 249, "emoji": "🍫", "desc": "A naturally sweet snack"},
    {"id": 4, "name": "Roasted Almonds", "price": 179, "emoji": "🌰", "desc": "Crunchy everyday nutrition"}
]

@app.route("/")
def home():
    return render_template("index.html", products=products)

@app.route("/add-to-cart/<int:product_id>", methods=["POST"])
def add_to_cart(product_id):
    product = next((p for p in products if p["id"] == product_id), None)
    if product is None:
        return redirect(url_for("home"))

    cart = session.get("cart", [])
    item = next((x for x in cart if x["id"] == product_id), None)

    if item:
        item["quantity"] += 1
    else:
        cart.append({
            "id": product["id"],
            "name": product["name"],
            "price": product["price"],
            "quantity": 1
        })

    session["cart"] = cart
    session.modified = True
    return redirect(url_for("cart"))

@app.route("/cart")
def cart():
    items = session.get("cart", [])
    total = sum(item["price"] * item["quantity"] for item in items)
    return render_template("cart.html", cart=items, total=total)

@app.route("/about")
def about():
    return render_template("about.html")

@app.route("/checkout")
def checkout():
    return """
    <h1>Thank you for shopping!</h1>
    <p>WhatsApp ordering will be configured before launch.</p>
    <a href="/">Back to Home</a>
    """

@app.route("/health")
def health():
    return {"status": "ok"}

if __name__ == "__main__":
    app.run(debug=True)
    
