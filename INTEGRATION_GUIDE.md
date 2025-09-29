# FlavorGraph: Frontend-Backend Integration Guide

## Overview

This guide explains how to integrate the Next.js frontend with the Python backend for the FlavorGraph project, demonstrating the algorithmic implementations for your Python subject.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    FlavorGraph System                        │
├─────────────────────────────────────────────────────────────┤
│  Frontend (Next.js)          │  Backend (Python FastAPI)    │
│  ├── Authentication          │  ├── Graph Theory            │
│  ├── Recipe Display          │  ├── Backtracking Algorithm  │
│  ├── User Interface          │  ├── Greedy Algorithm        │
│  └── API Integration         │  └── Recipe Intelligence     │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Setup

### 1. Start the Python Backend

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Start the backend server
python run.py
```

Backend will run on: `http://localhost:8000`
API Documentation: `http://localhost:8000/api/docs`

### 2. Start the Next.js Frontend

```bash
# In the main project directory
npm install
npm run dev
```

Frontend will run on: `http://localhost:3000`

## 🔗 API Integration Points

### 1. Recipe Suggestions (Dashboard Page)

**Frontend Integration:**
```typescript
// In app/dashboard/page.tsx - Replace sample data with API call
const fetchRecipes = async (ingredients: string[]) => {
  try {
    const response = await fetch('http://localhost:8000/api/recipes/suggest', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        available_ingredients: ingredients,
        dietary_restrictions: [],
        cuisine_preference: null,
        max_recipes: 10
      })
    });
    
    if (!response.ok) throw new Error('Failed to fetch recipes');
    return await response.json();
  } catch (error) {
    console.error('Error fetching recipes:', error);
    return [];
  }
};
```

**Algorithm Demonstration:**
- **Greedy Algorithm**: Fast initial filtering of recipes
- **Graph Theory**: Ingredient relationship analysis
- **Backtracking**: Optimal recipe combination selection

### 2. Ingredient Search and Substitutions

**Frontend Integration:**
```typescript
// Add to dashboard search functionality
const findSubstitutions = async (ingredient: string) => {
  try {
    const response = await fetch(`http://localhost:8000/api/ingredients/substitutions/${ingredient}?limit=5`);
    if (!response.ok) throw new Error('Failed to fetch substitutions');
    return await response.json();
  } catch (error) {
    console.error('Error finding substitutions:', error);
    return { substitutions: [] };
  }
};
```

**Algorithm Demonstration:**
- **Graph Theory**: Shortest path analysis for ingredient similarity
- **Centrality Measures**: Ingredient importance calculation

### 3. Recipe Gap Analysis

**Frontend Integration:**
```typescript
// For detailed recipe analysis
const analyzeRecipeGaps = async (availableIngredients: string[], recipeId: string) => {
  try {
    const response = await fetch('http://localhost:8000/api/ingredients/gap-analysis', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        available_ingredients: availableIngredients,
        target_recipe_id: recipeId
      })
    });
    
    if (!response.ok) throw new Error('Failed to analyze gaps');
    return await response.json();
  } catch (error) {
    console.error('Error analyzing gaps:', error);
    return null;
  }
};
```

**Algorithm Demonstration:**
- **Greedy Algorithm**: Optimal substitution selection
- **Graph Theory**: Ingredient relationship mapping

## 🧠 Algorithm Integration Examples

### 1. Enhanced Dashboard with Algorithms

Update `app/dashboard/page.tsx`:

```typescript
'use client'

import { useState, useEffect } from 'react'
import { RecipeCard } from "@/components/recipe-card"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Badge } from "@/components/ui/badge"

export default function DashboardPage() {
  const [recipes, setRecipes] = useState([])
  const [ingredients, setIngredients] = useState('')
  const [loading, setLoading] = useState(false)
  const [algorithmStats, setAlgorithmStats] = useState(null)

  const searchRecipes = async () => {
    if (!ingredients.trim()) return
    
    setLoading(true)
    try {
      const ingredientList = ingredients.split(',').map(i => i.trim())
      
      // Call Python backend with algorithms
      const response = await fetch('http://localhost:8000/api/recipes/suggest', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          available_ingredients: ingredientList,
          max_recipes: 12
        })
      })
      
      const data = await response.json()
      setRecipes(data)
      
      // Get algorithm demonstration
      const statsResponse = await fetch('http://localhost:8000/api/algorithms/demo')
      const stats = await statsResponse.json()
      setAlgorithmStats(stats)
      
    } catch (error) {
      console.error('Error:', error)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="container mx-auto p-6">
      <h1 className="text-3xl font-bold mb-6">Intelligent Recipe Navigator</h1>
      
      {/* Algorithm Info */}
      <div className="mb-6 p-4 bg-blue-50 rounded-lg">
        <h3 className="font-semibold mb-2">🧠 Powered by Advanced Algorithms:</h3>
        <div className="flex gap-2 flex-wrap">
          <Badge variant="secondary">Graph Theory</Badge>
          <Badge variant="secondary">Backtracking</Badge>
          <Badge variant="secondary">Greedy Algorithm</Badge>
        </div>
      </div>
      
      {/* Search Interface */}
      <div className="mb-6">
        <div className="flex gap-2">
          <Input
            placeholder="Enter ingredients (comma-separated): chicken, tomato, onion"
            value={ingredients}
            onChange={(e) => setIngredients(e.target.value)}
            className="flex-1"
          />
          <Button onClick={searchRecipes} disabled={loading}>
            {loading ? 'Analyzing...' : 'Find Recipes'}
          </Button>
        </div>
      </div>
      
      {/* Algorithm Performance */}
      {algorithmStats && (
        <div className="mb-6 p-4 bg-green-50 rounded-lg">
          <h3 className="font-semibold mb-2">📊 Algorithm Performance:</h3>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4 text-sm">
            <div>
              <strong>Graph Traversals:</strong> {algorithmStats.performance_metrics.graph_traversals}
            </div>
            <div>
              <strong>Greedy Selections:</strong> {algorithmStats.performance_metrics.greedy_selections}
            </div>
            <div>
              <strong>Backtracking Calls:</strong> {algorithmStats.performance_metrics.backtracking_calls}
            </div>
            <div>
              <strong>Execution Time:</strong> {algorithmStats.performance_metrics.total_execution_time.toFixed(3)}s
            </div>
          </div>
        </div>
      )}
      
      {/* Recipe Results */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {recipes.map((recipe) => (
          <div key={recipe.id} className="relative">
            <RecipeCard recipe={recipe} />
            
            {/* Algorithm Badges */}
            <div className="absolute top-2 right-2 flex flex-col gap-1">
              <Badge variant="outline" className="text-xs">
                Match: {(recipe.match_score * 100).toFixed(0)}%
              </Badge>
              <Badge variant="outline" className="text-xs">
                {recipe.algorithm_used}
              </Badge>
            </div>
            
            {/* Substitution Suggestions */}
            {recipe.substitution_suggestions && Object.keys(recipe.substitution_suggestions).length > 0 && (
              <div className="mt-2 p-2 bg-yellow-50 rounded text-xs">
                <strong>Substitutions:</strong>
                {Object.entries(recipe.substitution_suggestions).map(([ingredient, subs]) => (
                  <div key={ingredient}>
                    {ingredient} → {subs.join(', ')}
                  </div>
                ))}
              </div>
            )}
          </div>
        ))}
      </div>
    </div>
  )
}
```

### 2. Algorithm Demonstration Page

Create `app/algorithms/page.tsx`:

```typescript
'use client'

import { useState, useEffect } from 'react'
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card"
import { Badge } from "@/components/ui/badge"
import { Button } from "@/components/ui/button"

export default function AlgorithmsPage() {
  const [demoData, setDemoData] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetchAlgorithmDemo()
  }, [])

  const fetchAlgorithmDemo = async () => {
    try {
      const response = await fetch('http://localhost:8000/api/algorithms/demo')
      const data = await response.json()
      setDemoData(data)
    } catch (error) {
      console.error('Error fetching algorithm demo:', error)
    } finally {
      setLoading(false)
    }
  }

  if (loading) return <div>Loading algorithm demonstration...</div>

  return (
    <div className="container mx-auto p-6">
      <h1 className="text-3xl font-bold mb-6">Algorithm Implementation Showcase</h1>
      
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
        {/* Graph Theory */}
        <Card>
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              🕸️ Graph Theory
              <Badge variant="secondary">NetworkX</Badge>
            </CardTitle>
            <CardDescription>Ingredient relationship modeling</CardDescription>
          </CardHeader>
          <CardContent>
            {demoData?.graph_theory_example && (
              <div className="space-y-2 text-sm">
                <div><strong>Nodes:</strong> {demoData.graph_theory_example.metrics.nodes}</div>
                <div><strong>Edges:</strong> {demoData.graph_theory_example.metrics.edges}</div>
                <div><strong>Clustering:</strong> {demoData.graph_theory_example.metrics.average_clustering}</div>
                <div><strong>Diameter:</strong> {demoData.graph_theory_example.metrics.diameter}</div>
              </div>
            )}
          </CardContent>
        </Card>

        {/* Backtracking */}
        <Card>
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              🔄 Backtracking
              <Badge variant="secondary">Recursive</Badge>
            </CardTitle>
            <CardDescription>Optimal recipe combinations</CardDescription>
          </CardHeader>
          <CardContent>
            {demoData?.backtracking_example && (
              <div className="space-y-2 text-sm">
                <div><strong>Approach:</strong> {demoData.backtracking_example.approach}</div>
                <div><strong>Complexity:</strong> {demoData.backtracking_example.complexity}</div>
                <div><strong>Applications:</strong></div>
                <ul className="list-disc list-inside ml-2">
                  {demoData.backtracking_example.applications.map((app, i) => (
                    <li key={i}>{app}</li>
                  ))}
                </ul>
              </div>
            )}
          </CardContent>
        </Card>

        {/* Greedy Algorithm */}
        <Card>
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              ⚡ Greedy Algorithm
              <Badge variant="secondary">O(n log n)</Badge>
            </CardTitle>
            <CardDescription>Fast optimization decisions</CardDescription>
          </CardHeader>
          <CardContent>
            {demoData?.greedy_algorithm_example && (
              <div className="space-y-2 text-sm">
                <div><strong>Approach:</strong> {demoData.greedy_algorithm_example.approach}</div>
                <div><strong>Complexity:</strong> {demoData.greedy_algorithm_example.complexity}</div>
                <div><strong>Applications:</strong></div>
                <ul className="list-disc list-inside ml-2">
                  {demoData.greedy_algorithm_example.applications.map((app, i) => (
                    <li key={i}>{app}</li>
                  ))}
                </ul>
              </div>
            )}
          </CardContent>
        </Card>
      </div>

      {/* Performance Metrics */}
      <Card>
        <CardHeader>
          <CardTitle>📊 Real-time Performance Metrics</CardTitle>
          <CardDescription>Live algorithm execution statistics</CardDescription>
        </CardHeader>
        <CardContent>
          {demoData?.performance_metrics && (
            <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
              <div className="text-center p-4 bg-blue-50 rounded">
                <div className="text-2xl font-bold text-blue-600">
                  {demoData.performance_metrics.graph_traversals}
                </div>
                <div className="text-sm text-gray-600">Graph Traversals</div>
              </div>
              <div className="text-center p-4 bg-green-50 rounded">
                <div className="text-2xl font-bold text-green-600">
                  {demoData.performance_metrics.greedy_selections}
                </div>
                <div className="text-sm text-gray-600">Greedy Selections</div>
              </div>
              <div className="text-center p-4 bg-purple-50 rounded">
                <div className="text-2xl font-bold text-purple-600">
                  {demoData.performance_metrics.backtracking_calls}
                </div>
                <div className="text-sm text-gray-600">Backtracking Calls</div>
              </div>
              <div className="text-center p-4 bg-orange-50 rounded">
                <div className="text-2xl font-bold text-orange-600">
                  {demoData.performance_metrics.total_execution_time.toFixed(3)}s
                </div>
                <div className="text-sm text-gray-600">Total Execution Time</div>
              </div>
            </div>
          )}
        </CardContent>
      </Card>

      <div className="mt-6 text-center">
        <Button onClick={fetchAlgorithmDemo}>
          🔄 Refresh Metrics
        </Button>
      </div>
    </div>
  )
}
```

## 🎯 Testing the Integration

### 1. Test Recipe Suggestions
1. Start both frontend and backend
2. Go to Dashboard (`http://localhost:3000/dashboard`)
3. Enter ingredients: "chicken, tomato, onion"
4. Click "Find Recipes"
5. Observe algorithm-powered results with match scores

### 2. Test Algorithm Demonstration
1. Visit `http://localhost:3000/algorithms`
2. View real-time algorithm metrics
3. See graph theory, backtracking, and greedy algorithm statistics

### 3. Test API Directly
```bash
# Test recipe suggestions
curl -X POST "http://localhost:8000/api/recipes/suggest" \
     -H "Content-Type: application/json" \
     -d '{"available_ingredients": ["chicken", "tomato"], "max_recipes": 5}'

# Test substitutions
curl "http://localhost:8000/api/ingredients/substitutions/chicken?limit=3"

# Test algorithm demo
curl "http://localhost:8000/api/algorithms/demo"
```

## 📚 For Your Python Subject Presentation

### Key Points to Highlight:

1. **Graph Theory Implementation**
   - NetworkX library usage
   - Ingredient relationship modeling
   - Centrality measures for importance
   - Shortest path for similarity

2. **Backtracking Algorithm**
   - Recursive exploration with pruning
   - Constraint satisfaction
   - Multi-objective optimization
   - Performance optimization techniques

3. **Greedy Algorithm**
   - Local optimization strategy
   - Fast execution (O(n log n))
   - Good approximation results
   - Practical applications

4. **Real-world Application**
   - Practical problem solving
   - User-friendly interface
   - Performance metrics
   - Scalable architecture

### Demo Flow for Presentation:
1. Show the working application
2. Demonstrate recipe suggestions with ingredients
3. Explain algorithm choices in real-time
4. Show performance metrics
5. Discuss algorithm trade-offs and optimizations

## 🔧 Troubleshooting

### Common Issues:

1. **CORS Errors**: Ensure backend CORS is configured for `http://localhost:3000`
2. **Port Conflicts**: Backend on 8000, frontend on 3000
3. **API Connection**: Check if backend is running before frontend requests
4. **Dependencies**: Ensure all Python packages are installed

### Debug Commands:
```bash
# Check backend health
curl http://localhost:8000/api/health

# Check frontend build
npm run build

# View backend logs
python run.py  # Shows detailed logs
```

This integration demonstrates sophisticated algorithmic implementations in a practical, user-friendly application perfect for your Python subject presentation! 🎓🍳
