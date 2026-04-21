
html_content = '''<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SecureBank - Online Banking</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        bank: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            300: '#7dd3fc',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                            950: '#082f49',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        .glass-effect {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }
        .card-shine {
            background: linear-gradient(135deg, #0c4a6e 0%, #075985 50%, #0369a1 100%);
        }
        .animate-float {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        .animate-slide-in {
            animation: slideIn 0.5s ease-out;
        }
        @keyframes slideIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .chart-bar {
            transition: height 1s ease-out;
        }
        .nav-item.active {
            background: linear-gradient(90deg, #0ea5e9 0%, transparent 100%);
            border-left: 3px solid #fbbf24;
        }
        .transaction-row:hover {
            background: linear-gradient(90deg, #f0f9ff 0%, transparent 100%);
        }
        .security-badge {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
        }
        .gradient-text {
            background: linear-gradient(135deg, #0c4a6e 0%, #0ea5e9 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .bg-pattern {
            background-image: radial-gradient(circle at 1px 1px, rgba(14, 165, 233, 0.15) 1px, transparent 0);
            background-size: 40px 40px;
        }
    </style>
</head>
<body class="bg-slate-50 font-sans text-slate-800">

    <!-- Login Modal -->
    <div id="loginModal" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/80 backdrop-blur-sm">
        <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md mx-4 overflow-hidden animate-slide-in">
            <div class="bg-gradient-to-r from-bank-800 to-bank-600 p-8 text-center">
                <div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-4">
                    <i class="fas fa-university text-3xl text-white"></i>
                </div>
                <h2 class="text-2xl font-bold text-white">SecureBank</h2>
                <p class="text-bank-200 mt-1">Your Financial Future Starts Here</p>
            </div>
            <div class="p-8">
                <div class="space-y-4">
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-1">Username</label>
                        <div class="relative">
                            <i class="fas fa-user absolute left-3 top-3 text-slate-400"></i>
                            <input type="text" id="username" value="john.doe" class="w-full pl-10 pr-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none transition-all" placeholder="Enter username">
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-1">Password</label>
                        <div class="relative">
                            <i class="fas fa-lock absolute left-3 top-3 text-slate-400"></i>
                            <input type="password" id="password" value="password123" class="w-full pl-10 pr-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none transition-all" placeholder="Enter password">
                        </div>
                    </div>
                    <div class="flex items-center justify-between text-sm">
                        <label class="flex items-center">
                            <input type="checkbox" class="rounded border-slate-300 text-bank-600 focus:ring-bank-500">
                            <span class="ml-2 text-slate-600">Remember me</span>
                        </label>
                        <a href="#" class="text-bank-600 hover:text-bank-700 font-medium">Forgot password?</a>
                    </div>
                    <button onclick="login()" class="w-full bg-gradient-to-r from-bank-700 to-bank-600 text-white py-3 rounded-lg font-semibold hover:from-bank-800 hover:to-bank-700 transition-all transform hover:scale-[1.02] shadow-lg">
                        Sign In Securely
                    </button>
                </div>
                <div class="mt-6 text-center">
                    <p class="text-sm text-slate-500">Don't have an account? <a href="#" class="text-bank-600 font-medium hover:underline">Open Account</a></p>
                </div>
                <div class="mt-6 flex items-center justify-center gap-4 text-xs text-slate-400">
                    <span class="flex items-center gap-1"><i class="fas fa-shield-alt text-green-500"></i> 256-bit SSL</span>
                    <span class="flex items-center gap-1"><i class="fas fa-fingerprint text-green-500"></i> Biometric Ready</span>
                </div>
            </div>
        </div>
    </div>

    <!-- Main Dashboard (Hidden initially) -->
    <div id="dashboard" class="hidden">
        <!-- Top Navigation -->
        <nav class="bg-white border-b border-slate-200 sticky top-0 z-40">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between h-16">
                    <div class="flex items-center">
                        <div class="flex-shrink-0 flex items-center gap-3">
                            <div class="w-10 h-10 bg-gradient-to-br from-bank-700 to-bank-500 rounded-lg flex items-center justify-center shadow-lg">
                                <i class="fas fa-university text-white text-lg"></i>
                            </div>
                            <span class="text-xl font-bold gradient-text">SecureBank</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-4">
                        <button class="relative p-2 text-slate-400 hover:text-bank-600 transition-colors">
                            <i class="fas fa-bell text-xl"></i>
                            <span class="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full"></span>
                        </button>
                        <button class="relative p-2 text-slate-400 hover:text-bank-600 transition-colors">
                            <i class="fas fa-envelope text-xl"></i>
                            <span class="absolute top-1 right-1 w-2 h-2 bg-bank-500 rounded-full"></span>
                        </button>
                        <div class="flex items-center gap-3 pl-4 border-l border-slate-200">
                            <div class="text-right hidden sm:block">
                                <p class="text-sm font-semibold text-slate-800">John Doe</p>
                                <p class="text-xs text-slate-500">Premium Member</p>
                            </div>
                            <div class="w-10 h-10 bg-gradient-to-br from-bank-100 to-bank-200 rounded-full flex items-center justify-center border-2 border-bank-300">
                                <span class="text-bank-700 font-bold text-sm">JD</span>
                            </div>
                            <button onclick="logout()" class="text-slate-400 hover:text-red-500 transition-colors">
                                <i class="fas fa-sign-out-alt"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </nav>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <div class="flex flex-col lg:flex-row gap-8">
                <!-- Sidebar -->
                <aside class="lg:w-64 flex-shrink-0">
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                        <div class="p-4">
                            <nav class="space-y-1">
                                <a href="#" onclick="switchTab('overview')" id="nav-overview" class="nav-item active flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-700 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-home w-5 text-center"></i>
                                    Overview
                                </a>
                                <a href="#" onclick="switchTab('accounts')" id="nav-accounts" class="nav-item flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-600 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-wallet w-5 text-center"></i>
                                    Accounts
                                </a>
                                <a href="#" onclick="switchTab('transfer')" id="nav-transfer" class="nav-item flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-600 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-exchange-alt w-5 text-center"></i>
                                    Transfer
                                </a>
                                <a href="#" onclick="switchTab('payments')" id="nav-payments" class="nav-item flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-600 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-credit-card w-5 text-center"></i>
                                    Payments
                                </a>
                                <a href="#" onclick="switchTab('investments')" id="nav-investments" class="nav-item flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-600 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-chart-line w-5 text-center"></i>
                                    Investments
                                </a>
                                <a href="#" onclick="switchTab('statements')" id="nav-statements" class="nav-item flex items-center gap-3 px-4 py-3 text-sm font-medium text-slate-600 rounded-lg hover:bg-bank-50 transition-all">
                                    <i class="fas fa-file-alt w-5 text-center"></i>
                                    Statements
                                </a>
                            </nav>
                        </div>
                        <div class="border-t border-slate-200 p-4">
                            <div class="bg-gradient-to-br from-bank-50 to-bank-100 rounded-xl p-4 border border-bank-200">
                                <div class="flex items-center gap-2 mb-2">
                                    <div class="security-badge w-6 h-6 rounded-full flex items-center justify-center">
                                        <i class="fas fa-shield-alt text-white text-xs"></i>
                                    </div>
                                    <span class="text-xs font-semibold text-bank-800">Security Status</span>
                                </div>
                                <p class="text-xs text-bank-600 mb-2">Your account is fully protected</p>
                                <div class="w-full bg-bank-200 rounded-full h-1.5">
                                    <div class="bg-gradient-to-r from-green-400 to-green-500 h-1.5 rounded-full" style="width: 100%"></div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Quick Contact -->
                    <div class="mt-6 bg-white rounded-2xl shadow-sm border border-slate-200 p-4">
                        <h3 class="text-sm font-semibold text-slate-800 mb-3">Need Help?</h3>
                        <button class="w-full flex items-center gap-3 px-4 py-2 text-sm text-slate-600 hover:bg-bank-50 rounded-lg transition-all mb-2">
                            <i class="fas fa-comments text-bank-500"></i>
                            Live Chat
                        </button>
                        <button class="w-full flex items-center gap-3 px-4 py-2 text-sm text-slate-600 hover:bg-bank-50 rounded-lg transition-all">
                            <i class="fas fa-phone text-bank-500"></i>
                            1-800-SECURE
                        </button>
                    </div>
                </aside>

                <!-- Main Content -->
                <main class="flex-1">
                    <!-- Overview Tab -->
                    <div id="tab-overview" class="tab-content">
                        <!-- Welcome Banner -->
                        <div class="bg-gradient-to-r from-bank-800 via-bank-700 to-bank-600 rounded-2xl p-6 text-white mb-8 relative overflow-hidden">
                            <div class="absolute top-0 right-0 w-64 h-64 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2"></div>
                            <div class="absolute bottom-0 left-0 w-48 h-48 bg-white/5 rounded-full translate-y-1/2 -translate-x-1/2"></div>
                            <div class="relative z-10">
                                <p class="text-bank-200 text-sm mb-1">Welcome back,</p>
                                <h1 class="text-3xl font-bold mb-2">John Doe</h1>
                                <p class="text-bank-100">Last login: Today at 07:42 AM from New York, NY</p>
                            </div>
                        </div>

                        <!-- Account Cards -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                            <!-- Checking Account -->
                            <div class="card-shine rounded-2xl p-6 text-white relative overflow-hidden shadow-xl transform hover:scale-[1.02] transition-transform">
                                <div class="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full -translate-y-1/2 translate-x-1/2"></div>
                                <div class="relative z-10">
                                    <div class="flex justify-between items-start mb-8">
                                        <div>
                                            <p class="text-bank-200 text-sm mb-1">Checking Account</p>
                                            <p class="text-3xl font-bold">$24,562.80</p>
                                        </div>
                                        <div class="w-12 h-12 bg-white/20 rounded-full flex items-center justify-center backdrop-blur">
                                            <i class="fas fa-university text-xl"></i>
                                        </div>
                                    </div>
                                    <div class="flex justify-between items-end">
                                        <div>
                                            <p class="text-bank-200 text-xs mb-1">Account Number</p>
                                            <p class="font-mono text-sm tracking-wider">**** **** 4582</p>
                                        </div>
                                        <div class="flex gap-2">
                                            <span class="bg-white/20 px-3 py-1 rounded-full text-xs backdrop-blur">Active</span>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Savings Account -->
                            <div class="bg-gradient-to-br from-gold-500 to-gold-600 rounded-2xl p-6 text-white relative overflow-hidden shadow-xl transform hover:scale-[1.02] transition-transform">
                                <div class="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full -translate-y-1/2 translate-x-1/2"></div>
                                <div class="relative z-10">
                                    <div class="flex justify-between items-start mb-8">
                                        <div>
                                            <p class="text-yellow-100 text-sm mb-1">Savings Account</p>
                                            <p class="text-3xl font-bold">$67,890.45</p>
                                        </div>
                                        <div class="w-12 h-12 bg-white/20 rounded-full flex items-center justify-center backdrop-blur">
                                            <i class="fas fa-piggy-bank text-xl"></i>
                                        </div>
                                    </div>
                                    <div class="flex justify-between items-end">
                                        <div>
                                            <p class="text-yellow-100 text-xs mb-1">Interest Rate</p>
                                            <p class="font-semibold text-sm">3.25% APY</p>
                                        </div>
                                        <div class="flex gap-2">
                                            <span class="bg-white/20 px-3 py-1 rounded-full text-xs backdrop-blur">High Yield</span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Quick Actions -->
                        <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8">
                            <button onclick="switchTab('transfer')" class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 hover:shadow-md hover:border-bank-300 transition-all group">
                                <div class="w-12 h-12 bg-bank-50 rounded-full flex items-center justify-center mb-3 group-hover:bg-bank-100 transition-colors">
                                    <i class="fas fa-paper-plane text-bank-600 text-lg"></i>
                                </div>
                                <p class="font-medium text-slate-700 text-sm">Send Money</p>
                            </button>
                            <button class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 hover:shadow-md hover:border-bank-300 transition-all group">
                                <div class="w-12 h-12 bg-bank-50 rounded-full flex items-center justify-center mb-3 group-hover:bg-bank-100 transition-colors">
                                    <i class="fas fa-qrcode text-bank-600 text-lg"></i>
                                </div>
                                <p class="font-medium text-slate-700 text-sm">Scan & Pay</p>
                            </button>
                            <button class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 hover:shadow-md hover:border-bank-300 transition-all group">
                                <div class="w-12 h-12 bg-bank-50 rounded-full flex items-center justify-center mb-3 group-hover:bg-bank-100 transition-colors">
                                    <i class="fas fa-file-invoice text-bank-600 text-lg"></i>
                                </div>
                                <p class="font-medium text-slate-700 text-sm">Pay Bills</p>
                            </button>
                            <button class="bg-white p-4 rounded-xl shadow-sm border border-slate-200 hover:shadow-md hover:border-bank-300 transition-all group">
                                <div class="w-12 h-12 bg-bank-50 rounded-full flex items-center justify-center mb-3 group-hover:bg-bank-100 transition-colors">
                                    <i class="fas fa-plus-circle text-bank-600 text-lg"></i>
                                </div>
                                <p class="font-medium text-slate-700 text-sm">Top Up</p>
                            </button>
                        </div>

                        <!-- Recent Transactions & Chart -->
                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                            <!-- Transactions -->
                            <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200">
                                <div class="p-6 border-b border-slate-100 flex justify-between items-center">
                                    <h3 class="text-lg font-semibold text-slate-800">Recent Transactions</h3>
                                    <button class="text-bank-600 text-sm font-medium hover:text-bank-700">View All</button>
                                </div>
                                <div class="divide-y divide-slate-100">
                                    <div class="transaction-row p-4 flex items-center justify-between hover:bg-slate-50 transition-colors cursor-pointer">
                                        <div class="flex items-center gap-4">
                                            <div class="w-10 h-10 bg-red-50 rounded-full flex items-center justify-center">
                                                <i class="fas fa-shopping-bag text-red-500"></i>
                                            </div>
                                            <div>
                                                <p class="font-medium text-slate-800">Amazon Purchase</p>
                                                <p class="text-xs text-slate-500">Today, 09:23 AM</p>
                                            </div>
                                        </div>
                                        <span class="font-semibold text-red-600">-$127.50</span>
                                    </div>
                                    <div class="transaction-row p-4 flex items-center justify-between hover:bg-slate-50 transition-colors cursor-pointer">
                                        <div class="flex items-center gap-4">
                                            <div class="w-10 h-10 bg-green-50 rounded-full flex items-center justify-center">
                                                <i class="fas fa-arrow-down text-green-500"></i>
                                            </div>
                                            <div>
                                                <p class="font-medium text-slate-800">Salary Deposit</p>
                                                <p class="text-xs text-slate-500">Yesterday, 05:00 PM</p>
                                            </div>
                                        </div>
                                        <span class="font-semibold text-green-600">+$5,200.00</span>
                                    </div>
                                    <div class="transaction-row p-4 flex items-center justify-between hover:bg-slate-50 transition-colors cursor-pointer">
                                        <div class="flex items-center gap-4">
                                            <div class="w-10 h-10 bg-blue-50 rounded-full flex items-center justify-center">
                                                <i class="fas fa-bolt text-blue-500"></i>
                                            </div>
                                            <div>
                                                <p class="font-medium text-slate-800">Electric Bill</p>
                                                <p class="text-xs text-slate-500">Apr 18, 02:15 PM</p>
                                            </div>
                                        </div>
                                        <span class="font-semibold text-red-600">-$89.20</span>
                                    </div>
                                    <div class="transaction-row p-4 flex items-center justify-between hover:bg-slate-50 transition-colors cursor-pointer">
                                        <div class="flex items-center gap-4">
                                            <div class="w-10 h-10 bg-purple-50 rounded-full flex items-center justify-center">
                                                <i class="fas fa-utensils text-purple-500"></i>
                                            </div>
                                            <div>
                                                <p class="font-medium text-slate-800">Restaurant</p>
                                                <p class="text-xs text-slate-500">Apr 17, 08:30 PM</p>
                                            </div>
                                        </div>
                                        <span class="font-semibold text-red-600">-$45.00</span>
                                    </div>
                                    <div class="transaction-row p-4 flex items-center justify-between hover:bg-slate-50 transition-colors cursor-pointer">
                                        <div class="flex items-center gap-4">
                                            <div class="w-10 h-10 bg-yellow-50 rounded-full flex items-center justify-center">
                                                <i class="fas fa-gas-pump text-yellow-600"></i>
                                            </div>
                                            <div>
                                                <p class="font-medium text-slate-800">Gas Station</p>
                                                <p class="text-xs text-slate-500">Apr 16, 11:45 AM</p>
                                            </div>
                                        </div>
                                        <span class="font-semibold text-red-600">-$52.30</span>
                                    </div>
                                </div>
                            </div>

                            <!-- Spending Chart -->
                            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6">
                                <h3 class="text-lg font-semibold text-slate-800 mb-6">Spending Overview</h3>
                                <div class="space-y-4">
                                    <div>
                                        <div class="flex justify-between text-sm mb-1">
                                            <span class="text-slate-600">Shopping</span>
                                            <span class="font-medium text-slate-800">$450</span>
                                        </div>
                                        <div class="w-full bg-slate-100 rounded-full h-2">
                                            <div class="bg-gradient-to-r from-bank-400 to-bank-500 h-2 rounded-full" style="width: 45%"></div>
                                        </div>
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-sm mb-1">
                                            <span class="text-slate-600">Food & Dining</span>
                                            <span class="font-medium text-slate-800">$280</span>
                                        </div>
                                        <div class="w-full bg-slate-100 rounded-full h-2">
                                            <div class="bg-gradient-to-r from-gold-400 to-gold-500 h-2 rounded-full" style="width: 28%"></div>
                                        </div>
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-sm mb-1">
                                            <span class="text-slate-600">Transportation</span>
                                            <span class="font-medium text-slate-800">$150</span>
                                        </div>
                                        <div class="w-full bg-slate-100 rounded-full h-2">
                                            <div class="bg-gradient-to-r from-green-400 to-green-500 h-2 rounded-full" style="width: 15%"></div>
                                        </div>
                                    </div>
                                    <div>
                                        <div class="flex justify-between text-sm mb-1">
                                            <span class="text-slate-600">Utilities</span>
                                            <span class="font-medium text-slate-800">$120</span>
                                        </div>
                                        <div class="w-full bg-slate-100 rounded-full h-2">
                                            <div class="bg-gradient-to-r from-purple-400 to-purple-500 h-2 rounded-full" style="width: 12%"></div>
                                        </div>
                                    </div>
                                </div>
                                <div class="mt-6 pt-6 border-t border-slate-100">
                                    <div class="flex justify-between items-center">
                                        <span class="text-sm text-slate-500">Total Spent</span>
                                        <span class="text-xl font-bold text-slate-800">$1,000</span>
                                    </div>
                                    <p class="text-xs text-slate-400 mt-1">This month</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Transfer Tab -->
                    <div id="tab-transfer" class="tab-content hidden">
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-8 max-w-2xl mx-auto">
                            <div class="text-center mb-8">
                                <div class="w-16 h-16 bg-bank-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                    <i class="fas fa-exchange-alt text-2xl text-bank-600"></i>
                                </div>
                                <h2 class="text-2xl font-bold text-slate-800">Transfer Money</h2>
                                <p class="text-slate-500 mt-1">Send money securely to any account</p>
                            </div>

                            <form onsubmit="handleTransfer(event)" class="space-y-6">
                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">From Account</label>
                                    <select class="w-full px-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none bg-slate-50">
                                        <option>Checking Account - $24,562.80</option>
                                        <option>Savings Account - $67,890.45</option>
                                    </select>
                                </div>

                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">To Account</label>
                                    <div class="relative">
                                        <input type="text" class="w-full px-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none pl-12" placeholder="Account number or beneficiary name">
                                        <i class="fas fa-user absolute left-4 top-3.5 text-slate-400"></i>
                                    </div>
                                </div>

                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">Amount</label>
                                    <div class="relative">
                                        <span class="absolute left-4 top-3.5 text-slate-500 font-semibold">$</span>
                                        <input type="number" id="transferAmount" class="w-full px-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none pl-10" placeholder="0.00">
                                    </div>
                                </div>

                                <div>
                                    <label class="block text-sm font-medium text-slate-700 mb-2">Transfer Note</label>
                                    <textarea class="w-full px-4 py-3 border border-slate-200 rounded-lg focus:ring-2 focus:ring-bank-500 focus:border-transparent outline-none resize-none" rows="2" placeholder="Add a note (optional)"></textarea>
                                </div>

                                <div class="bg-bank-50 rounded-lg p-4 border border-bank-100">
                                    <div class="flex items-start gap-3">
                                        <i class="fas fa-info-circle text-bank-600 mt-0.5"></i>
                                        <div class="text-sm text-bank-800">
                                            <p class="font-medium">Transfer Details</p>
                                            <p class="text-bank-600 mt-1">Daily limit: $10,000.00</p>
                                            <p class="text-bank-600">Fee: $0.00 for internal transfers</p>
                                        </div>
                                    </div>
                                </div>

                                <button type="submit" class="w-full bg-gradient-to-r from-bank-700 to-bank-600 text-white py-4 rounded-lg font-semibold hover:from-bank-800 hover:to-bank-700 transition-all transform hover:scale-[1.02] shadow-lg">
                                    Confirm Transfer
                                </button>
                            </form>
                        </div>
                    </div>

                    <!-- Other tabs placeholder -->
                    <div id="tab-accounts" class="tab-content hidden">
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-12 text-center">
                            <div class="w-20 h-20 bg-bank-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-wallet text-3xl text-bank-400"></i>
                            </div>
                            <h3 class="text-xl font-semibold text-slate-800 mb-2">Accounts Management</h3>
                            <p class="text-slate-500">View and manage all your accounts in one place.</p>
                        </div>
                    </div>

                    <div id="tab-payments" class="tab-content hidden">
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-12 text-center">
                            <div class="w-20 h-20 bg-bank-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-credit-card text-3xl text-bank-400"></i>
                            </div>
                            <h3 class="text-xl font-semibold text-slate-800 mb-2">Bill Payments</h3>
                            <p class="text-slate-500">Pay your bills and manage recurring payments.</p>
                        </div>
                    </div>

                    <div id="tab-investments" class="tab-content hidden">
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-12 text-center">
                            <div class="w-20 h-20 bg-bank-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-chart-line text-3xl text-bank-400"></i>
                            </div>
                            <h3 class="text-xl font-semibold text-slate-800 mb-2">Investment Portfolio</h3>
                            <p class="text-slate-500">Track your investments and market performance.</p>
                        </div>
                    </div>

                    <div id="tab-statements" class="tab-content hidden">
                        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-12 text-center">
                            <div class="w-20 h-20 bg-bank-50 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fas fa-file-alt text-3xl text-bank-400"></i>
                            </div>
                            <h3 class="text-xl font-semibold text-slate-800 mb-2">Account Statements</h3>
                            <p class="text-slate-500">Download and view your monthly statements.</p>
                        </div>
                    </div>
                </main>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-4 right-4 bg-white rounded-lg shadow-2xl border border-slate-200 p-4 transform translate-y-20 opacity-0 transition-all duration-300 z-50 flex items-center gap-3">
        <div id="toastIcon" class="w-10 h-10 rounded-full flex items-center justify-center">
            <i class="fas fa-check text-white"></i>
        </div>
        <div>
            <p id="toastTitle" class="font-semibold text-slate-800">Success</p>
            <p id="toastMessage" class="text-sm text-slate-500">Operation completed successfully</p>
        </div>
    </div>

    <script>
        function login() {
            const username = document.getElementById('username').value;
            const password = document.getElementById('password').value;
            
            if (username && password) {
                document.getElementById('loginModal').classList.add('hidden');
                document.getElementById('dashboard').classList.remove('hidden');
                showToast('Welcome back, John!', 'success');
            } else {
                showToast('Please enter valid credentials', 'error');
            }
        }

        function logout() {
            document.getElementById('dashboard').classList.add('hidden');
            document.getElementById('loginModal').classList.remove('hidden');
            document.getElementById('loginModal').classList.remove('hidden');
        }

        function switchTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.add('hidden');
            });
            
            // Show selected tab
            document.getElementById('tab-' + tabName).classList.remove('hidden');
            
            // Update navigation
            document.querySelectorAll('.nav-item').forEach(nav => {
                nav.classList.remove('active');
                nav.classList.remove('bg-gradient-to-r');
                nav.classList.remove('from-bank-50');
                nav.classList.remove('to-transparent');
                nav.classList.remove('border-l-3');
                nav.classList.remove('border-gold-400');
            });
            
            const activeNav = document.getElementById('nav-' + tabName);
            activeNav.classList.add('active');
        }

        function handleTransfer(event) {
            event.preventDefault();
            const amount = document.getElementById('transferAmount').value;
            if (amount && amount > 0) {
                showToast(`Transfer of $${amount} initiated successfully`, 'success');
                document.getElementById('transferAmount').value = '';
            } else {
                showToast('Please enter a valid amount', 'error');
            }
        }

        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const toastIcon = document.getElementById('toastIcon');
            const toastTitle = document.getElementById('toastTitle');
            const toastMessage = document.getElementById('toastMessage');
            
            if (type === 'success') {
                toastIcon.className = 'w-10 h-10 bg-green-500 rounded-full flex items-center justify-center';
                toastIcon.innerHTML = '<i class="fas fa-check text-white"></i>';
                toastTitle.textContent = 'Success';
            } else {
                toastIcon.className = 'w-10 h-10 bg-red-500 rounded-full flex items-center justify-center';
                toastIcon.innerHTML = '<i class="fas fa-exclamation text-white"></i>';
                toastTitle.textContent = 'Error';
            }
            
            toastMessage.textContent = message;
            
            toast.classList.remove('translate-y-20', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
                toast.classList.remove('translate-y-0', 'opacity-100');
            }, 3000);
        }

        // Add enter key support for login
        document.getElementById('password').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                login();
            }
        });
    </script>
</body>
</html>'''

with open('/mnt/agents/output/banking_website.html', 'w', encoding='utf-8') as f:
    f.write(html_content)

print("✅ Banking website created successfully!")
print("📁 File saved to: /mnt/agents/output/banking_website.html")
