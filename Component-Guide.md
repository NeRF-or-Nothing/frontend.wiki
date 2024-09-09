# Component Guide

This guide provides an overview of the main components in the NeRF-or-Nothing application and their responsibilities.

## App Component

`App.tsx`

The root component of the application. It sets up the Mantine provider, routing, and the authentication context.

Key features:
- Wraps the entire application with `MantineProvider` for theming
- Sets up routing with `BrowserRouter`
- Provides the `AuthProvider` for global authentication state

## Home Component

`Home.tsx`

The landing page and main interface for creating new scenes.

Key features:
- Displays a welcome message and instructions
- Includes the `VideoUpload` component for uploading new videos to backend
- Shows job information and progress for the current scene processing

## Scene Component

`Scene.tsx`

Displays individual 3D scenes and allows interaction with them.

Key features:
- Fetches scene metadata and output data
- Renders the 3D scene using `OutputViewer`
- Provides controls for selecting different output types and iterations

## SceneHistory Component

`SceneHistory.tsx`

Shows the user's previously created scenes.

Key features:
- Fetches and displays a list of the user's scenes
- Shows thumbnails and names for each scene
- Allows navigation to individual scenes
- Pagination integrated with local storage to reduce browser load.

## Login and Signup Components

`Login.tsx` and `Signup.tsx`

Handle user authentication.

Key features:
- Provide forms for user login and registration
- Integrate with the authentication API
- Update the global authentication state on successful login/signup

## Header Component

`Header.tsx`

The application's navigation bar.

Key features:
- Displays navigation links
- Shows user account information when logged in
- Provides login/logout functionality

## SplatCloudHandler Component

`SplatCloudHandler.tsx`

Handles the rendering of 3D splat cloud data.

Key features:
- Integrates with Three.js for 3D rendering
- Manages user interactions with the 3D scene
- Handles different control types for scene navigation

## VideoUpload Component

`VideoUpload.tsx`

Allows users to upload videos for scene creation.

Key features:
- Provides a file input for video selection
- Includes a `ConfigSelector` for setting processing options
- Handles the upload process and communicates with the backend API

## Best Practices

When creating or modifying components:

1. Use functional components with hooks
2. Keep components focused on a single responsibility
3. Use TypeScript for prop type definitions
4. Implement error handling and loading states
5. Use Mantine UI components for consistent styling
6. Extract reusable logic into custom hooks
7. Use meaningful names for components, props, and functions

For more detailed information on specific components, refer to the inline documentation in each component file.