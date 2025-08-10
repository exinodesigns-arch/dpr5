# ARKEY INFRAAA - Construction Management System

## Overview

ARKEY INFRAAA is a comprehensive construction management system designed to streamline project management, labor tracking, attendance monitoring, and material management for construction companies. The system provides a centralized platform for managing multiple construction projects, tracking worker assignments, monitoring daily attendance, and maintaining project documentation through photo uploads.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

The client application is built using React with TypeScript and follows a modern single-page application (SPA) architecture:

- **Framework**: React 18 with TypeScript for type safety
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Framework**: shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **File Uploads**: Uppy for file upload functionality with AWS S3 integration

The application uses a feature-based folder structure with shared components and follows modern React patterns including hooks, context, and functional components.

### Backend Architecture

The server is built with Express.js and follows a REST API architecture:

- **Framework**: Express.js with TypeScript
- **API Design**: RESTful endpoints with consistent JSON responses
- **Error Handling**: Centralized error handling middleware
- **Logging**: Request/response logging with timing metrics
- **File Handling**: Multer for multipart form data processing

The backend implements a clean separation of concerns with dedicated modules for routing, storage, and object management.

### Data Storage Solutions

The system uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations:

- **Database**: PostgreSQL with Neon serverless hosting
- **ORM**: Drizzle ORM providing type-safe queries and schema management
- **Migrations**: Drizzle Kit for database schema migrations
- **Schema Design**: Relational design with proper foreign key constraints and cascade deletes

The database schema includes tables for projects, workers, project-worker assignments, work items, attendance records, materials, and project photos.

### Authentication and Authorization

The system implements object-level access control:

- **Object Storage ACL**: Custom access control policies for file uploads
- **Permission System**: Read/write permissions with group-based access control
- **Access Groups**: Flexible group types (USER_LIST, EMAIL_DOMAIN, GROUP_MEMBER, SUBSCRIBER)

Authentication appears to be handled through external providers integrated with the object storage system.

### File Storage and Management

The application uses Google Cloud Storage for file management:

- **Storage Provider**: Google Cloud Storage with Replit sidecar integration
- **Upload Strategy**: Direct-to-cloud uploads with presigned URLs
- **Access Control**: Custom ACL policies for object-level permissions
- **File Types**: Support for project photos and document uploads

## External Dependencies

### Third-party Services

- **Neon Database**: PostgreSQL hosting service for data persistence
- **Google Cloud Storage**: Object storage for file uploads and media
- **Replit Sidecar**: Authentication and credential management for cloud services

### Key Libraries and Frameworks

- **Frontend**: React, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form, Zod, Wouter, Uppy
- **Backend**: Express.js, Drizzle ORM, Multer, csv-parser
- **Database**: PostgreSQL with Neon serverless
- **Development Tools**: Vite for build tooling, ESBuild for server bundling, TypeScript for type checking

### Build and Development

- **Build Tool**: Vite for frontend bundling with React plugin
- **Server Bundling**: ESBuild for production server builds  
- **Development**: Hot module replacement and runtime error overlays
- **Package Management**: NPM with lockfile for dependency management

The system is designed to be deployed on Replit with integrated development tooling and automatic deployments.

## Recent Changes

### Site Log Feature Implementation - Completed Successfully ✓
- **Database Integration**: Successfully migrated site logs and site log photos tables to PostgreSQL with proper foreign key relationships
- **API Implementation**: Complete CRUD operations for site logs with validation, duplicate prevention, and error handling  
- **UI Implementation**: Comprehensive daily logging form with labor hours, materials, equipment, visitors, safety notes, and delays tracking
- **Navigation Integration**: Site Log button added to project detail pages alongside Daily Progress Reports
- **Data Validation**: Full form validation with Zod schemas and proper error messages
- **Real-time Updates**: Site logs update immediately after creation with proper cache invalidation
- **Testing Verified**: Site log creation, retrieval, and display all working correctly with authentic project data

### Weather Conditions Removal - Completed Successfully ✓
- **Complete Feature Removal**: Weather Conditions field completely removed from both Site Log and Daily Progress Report forms per user request
- **Database Schema Updated**: Removed weather and temperature columns from site_logs table schema
- **Form Validation Updated**: Updated Zod schemas to exclude weather-related fields
- **UI Cleanup**: Removed all weather condition input fields and related icons from forms
- **Mobile Optimization**: Enhanced photo upload functionality with camera and gallery access using Uppy webcam integration

### Project Editing Functionality - Completed Successfully ✓
- **Comprehensive Edit Modal**: Created EditProjectModal component with full project details editing capabilities
- **Edit Button Integration**: Added edit icon button next to project names in project detail pages for easy access
- **Complete Field Support**: Supports editing project name, location, owner name, start date, and description
- **Advanced Photo Management**: 
  - Photo upload functionality with ObjectUploader component and camera/gallery access
  - Individual photo removal with delete button on each photo
  - "Delete All Photos" bulk deletion functionality for existing project images
  - Proper photo loading with IDs for deletion tracking
- **Real-time Updates**: Project changes update immediately with proper cache invalidation
- **Form Validation**: Complete form validation with Zod schemas and proper error handling
- **Backend Integration**: Utilizes existing project update API endpoints with proper data persistence
- **Error Handling**: Comprehensive error handling for photo operations with user-friendly notifications

### Application Rebranding - Completed Successfully ✓
- **New Company Branding**: Updated application from "BuildTracker/ConstructPro" to "ARKEY INFRAAA"
- **Logo Integration**: Implemented company logo throughout the application (desktop and mobile sidebars)
- **Brand Colors**: Updated to use amber/gold color scheme to match company branding
- **Tagline Integration**: Added "TRUST BUILD HERE" tagline as company motto
- **Documentation Updates**: Updated replit.md and HTML title to reflect new branding

### Enhanced DPR System with Date-Based Editing and Comprehensive Reports - Completed Successfully ✓
- **Date-Based DPR Management**: DPR system now saves data for specific dates and displays existing data when editing previous dates
- **Auto-Load Existing Data**: When selecting a date that already has a DPR, all form fields automatically populate with saved data including labor details, work activities, materials, expenses, and photos
- **Photo Upload Fix**: Resolved image loading issues by implementing URL normalization for Google Storage URLs to local object paths
- **Comprehensive Reports Page**: Created dedicated reports page (`/projects/:id/reports`) with weekly, monthly, and custom date range options
- **Complete Report Data**: Reports include all DPR components - labor details, work activities, material inventory, and daily expenses
- **Export Functionality**: Added preview and PDF/HTML export options for all report types with professional formatting
- **Navigation Integration**: Added Reports button to project detail pages for easy access
- **Real-time Data Loading**: Enhanced form system to detect date changes and automatically load corresponding DPR data for seamless editing experience

### Reports Data Analytics Fix - Completed Successfully ✓
- **Critical Data Mismatch Resolution**: Fixed field name inconsistencies between database storage and analytics calculations
- **Labor Hours Calculation**: Enhanced to handle both 'overtimeHours' and 'hoursWorked' fields with intelligent fallback to 8-hour default
- **Data Quality Enhancement**: Added robust filtering to exclude empty, null, or invalid data entries from analytics
- **Work Activities Analytics**: Improved categorization with meaningful defaults and proper data validation
- **Material Usage Analytics**: Enhanced to filter materials with valid names and provide accurate inventory tracking
- **Expense Analytics**: Refined to include only expenses with valid amounts and meaningful categorization
- **Comprehensive Data Processing**: Added data quality checks and fallback handling throughout analytics generation