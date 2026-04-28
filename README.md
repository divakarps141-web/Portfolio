# Divakar p - Portfolio Website

A modern, responsive portfolio website showcasing web development, UI/UX design, and app development services.

## Features

- Responsive design
- Smooth navigation with multiple sections
- Home, About, Services, Testimonials, and Contact sections
- Social media integration
- Professional styling with custom CSS

## Files

- `index.html` - Main entry point for GitHub Pages
- `style.css` - Styling for the website
- `divakar.jpeg` - Profile image

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the `+` icon and select **New repository**
3. Name it `your-username.github.io` (replace `your-username` with your GitHub username)
4. Make it **Public**
5. Click **Create repository**

### Step 2: Push Your Code
```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/your-username/your-username.github.io.git
git push -u origin main
```

### Step 3: Access Your Portfolio
Your website will be live at: `https://your-username.github.io`

## Next Steps

- Update the social media links with your actual profiles
- Replace `divakar.jpeg` with your own profile image
- Update the contact form to work (consider using a service like Formspree)
- Customize the color scheme in `style.css` (check the `:root` section)

## Customization

### Change Colors
Edit the CSS variables in `style.css`:
```css
:root {
    --bg-color: #fff;
    --snd-bg-color: hsl(0, 56%, 82%);
    --text-color: #000;
    --main-color: #4f1217;
}
```

## Notes

- All file paths are relative, which works perfectly with GitHub Pages
- The website is fully responsive and mobile-friendly
- Uses Boxicons for social media and service icons
