
import 'package:flutter/material.dart';
import 'firestore_auth.dart';

class AuthOperationPage extends StatefulWidget {
  const AuthOperationPage({super.key});

  @override
  State<AuthOperationPage> createState() => _AuthOperationPageState();
}

class _AuthOperationPageState extends State<AuthOperationPage> {
  final TextEditingController _emailController = TextEditingController();
  final TextEditingController _passwordController = TextEditingController();
  String _result = '';
  bool _isLogin = true;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Packing Checklist - Authentication'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Text(
              _isLogin ? 'Login to Packing Checklist' : 'Sign Up for Packing Checklist',
              style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 32),
            TextField(
              controller: _emailController,
              decoration: const InputDecoration(
                labelText: 'Email',
                border: OutlineInputBorder(),
              ),
              keyboardType: TextInputType.emailAddress,
            ),
            const SizedBox(height: 16),
            TextField(
              controller: _passwordController,
              decoration: const InputDecoration(
                labelText: 'Password',
                border: OutlineInputBorder(),
              ),
              obscureText: true,
            ),
            const SizedBox(height: 24),
            ElevatedButton(
              onPressed: _isLogin ? _login : _signUp,
              child: Text(_isLogin ? 'Login' : 'Sign Up'),
            ),
            const SizedBox(height: 16),
            TextButton(
              onPressed: () {
                setState(() {
                  _isLogin = !_isLogin;
                  _result = '';
                });
              },
              child: Text(_isLogin ? 'Need an account? Sign Up' : 'Already have an account? Login'),
            ),
            const SizedBox(height: 16),
            Text(
              _result,
              style: const TextStyle(fontSize: 16),
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 32),
            const Text(
              'Manual Firestore Authentication',
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 16),
            const Text(
              'This demonstrates manual authentication without Firebase Auth. '
              'All data operations work directly with Firestore using API keys.',
              style: TextStyle(fontSize: 14, color: Colors.grey),
              textAlign: TextAlign.center,
            ),
          ],
        ),
      ),
    );
  }

  Future<void> _login() async {
    if (_emailController.text.isEmpty || _passwordController.text.isEmpty) {
      setState(() {
        _result = 'Please enter email and password';
      });
      return;
    }

    try {
      // For manual authentication, we'll just simulate login
      // In a real implementation, you'd verify credentials against Firestore
      await FirestoreAuth.initializeWithApiKey('demo-api-key', 'demo-project');
      setState(() {
        _result = 'Login successful!';
      });
      // Navigate back to home page
      Navigator.of(context).pop();
    } catch (e) {
      setState(() {
        _result = 'Login failed: $e';
      });
    }
  }

  Future<void> _signUp() async {
    if (_emailController.text.isEmpty || _passwordController.text.isEmpty) {
      setState(() {
        _result = 'Please enter email and password';
      });
      return;
    }

    try {
      // For manual authentication, we'll just simulate signup
      // In a real implementation, you'd create user in Firestore
      await FirestoreAuth.initializeWithApiKey('demo-api-key', 'demo-project');
      setState(() {
        _result = 'Sign up successful!';
      });
      // Navigate back to home page
      Navigator.of(context).pop();
    } catch (e) {
      setState(() {
        _result = 'Sign up failed: $e';
      });
    }
  }
}
